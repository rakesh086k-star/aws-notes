
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

try {
    Import-Module Az.Accounts -ErrorAction Stop
    Import-Module Az.Compute -ErrorAction Stop

    Connect-AzAccount -Identity -ErrorAction Stop | Out-Null

    $GuestScript = @'
$ErrorActionPreference = "Stop"

try {
    # STEP 1: Validate TPM
    $TPM = Get-Tpm

    if (-not $TPM.TpmPresent -or -not $TPM.TpmReady) {
        throw "TPM is not present or not ready."
    }

    # STEP 2: Read current BitLocker status
    $Volume = Get-BitLockerVolume -MountPoint "C:" -ErrorAction Stop

    $Status = [string]$Volume.VolumeStatus

    # If encryption is already running or complete, do not start again.
    if ($Status -eq "EncryptionInProgress") {
        $Result = "Encryption is already in progress."
    }
    elseif ($Status -eq "FullyEncrypted") {
        $Result = "Drive is already fully encrypted."
    }
    elseif ($Status -eq "FullyDecrypted") {

        # STEP 3: Create a fresh Recovery Password protector
        $OldRecoveryIDs = @(
            $Volume.KeyProtector |
            Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
            ForEach-Object { $_.KeyProtectorId }
        )

        Add-BitLockerKeyProtector `
            -MountPoint "C:" `
            -RecoveryPasswordProtector `
            -ErrorAction Stop | Out-Null

        $Volume = Get-BitLockerVolume -MountPoint "C:"

        $NewRecovery = $Volume.KeyProtector |
            Where-Object {
                $_.KeyProtectorType -eq "RecoveryPassword" -and
                $_.KeyProtectorId -notin $OldRecoveryIDs
            } |
            Select-Object -Last 1

        if (-not $NewRecovery -or
            [string]::IsNullOrWhiteSpace($NewRecovery.RecoveryPassword)) {
            throw "New Recovery Password could not be obtained."
        }

        # STEP 4: Save Recovery Password locally
        $Folder = "C:\Temp"
        New-Item -Path $Folder -ItemType Directory -Force | Out-Null

        $KeyFile = Join-Path $Folder (
            "BitLocker-Recovery-{0}.txt" -f $env:COMPUTERNAME
        )

        $KeyContent = @"
ComputerName: $env:COMPUTERNAME
Drive: C:
Recovery Password: $($NewRecovery.RecoveryPassword)
Protector ID: $($NewRecovery.KeyProtectorId)
Generated UTC: $([DateTime]::UtcNow.ToString("yyyy-MM-dd HH:mm:ss"))
"@

        Set-Content -Path $KeyFile -Value $KeyContent -Encoding UTF8 -Force

        # Restrict file permissions
        & icacls.exe $KeyFile /inheritance:r /grant:r `
            "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

        if ($LASTEXITCODE -ne 0) {
            throw "Could not secure the Recovery Key file."
        }

        if (-not (Test-Path $KeyFile) -or
            (Get-Item $KeyFile).Length -le 0) {
            throw "Recovery Key file is missing or empty."
        }

        # STEP 5: Remove old Recovery Password protectors
        foreach ($ID in $OldRecoveryIDs) {
            Remove-BitLockerKeyProtector `
                -MountPoint "C:" `
                -KeyProtectorId $ID `
                -ErrorAction Stop
        }

        # STEP 6: Remove existing TPM protector(s)
        $Volume = Get-BitLockerVolume -MountPoint "C:"

        $TPMProtectors = @(
            $Volume.KeyProtector |
            Where-Object { $_.KeyProtectorType -eq "Tpm" }
        )

        foreach ($Protector in $TPMProtectors) {
            Remove-BitLockerKeyProtector `
                -MountPoint "C:" `
                -KeyProtectorId $Protector.KeyProtectorId `
                -ErrorAction Stop
        }

        # STEP 7: Enable BitLocker with TPM protector
        Enable-BitLocker `
            -MountPoint "C:" `
            -EncryptionMethod XtsAes256 `
            -UsedSpaceOnly `
            -TpmProtector `
            -SkipHardwareTest `
            -ErrorAction Stop | Out-Null

        $Result = "BitLocker encryption successfully initiated."
    }
    else {
        throw "Unexpected BitLocker volume status: $Status"
    }

    # STEP 8: Return status only. Never return the Recovery Password.
    $FinalVolume = Get-BitLockerVolume -MountPoint "C:"

    [PSCustomObject]@{
        Status               = "Success"
        ComputerName         = $env:COMPUTERNAME
        VolumeStatus         = [string]$FinalVolume.VolumeStatus
        ProtectionStatus     = [string]$FinalVolume.ProtectionStatus
        EncryptionPercentage = $FinalVolume.EncryptionPercentage
        RecoveryFileCreated  = if (Test-Path $KeyFile) { $true } else { $false }
        Message              = $Result
    } | ConvertTo-Json -Compress
}
catch {
    [PSCustomObject]@{
        Status       = "Failed"
        ComputerName = $env:COMPUTERNAME
        Error        = $_.Exception.Message
    } | ConvertTo-Json -Compress

    exit 1
}
'@

    # Execute script inside the selected Azure VM
    $RunResult = Invoke-AzVMRunCommand `
        -ResourceGroupName $ResourceGroupName `
        -VMName $VMName `
        -CommandId "RunPowerShellScript" `
        -ScriptString $GuestScript `
        -ErrorAction Stop

    foreach ($Entry in $RunResult.Value) {
        if ($Entry.Message) {
            Write-Output $Entry.Message
        }
    }
}
catch {
    Write-Error ("Runbook failed: " + $_.Exception.Message)
    throw
}
