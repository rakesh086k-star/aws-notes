
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

try {
    # Connect to Azure using Automation Account Managed Identity
    Import-Module Az.Accounts -ErrorAction Stop
    Import-Module Az.Compute -ErrorAction Stop

    Connect-AzAccount -Identity -ErrorAction Stop | Out-Null

    # PowerShell script to execute inside the target VM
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

    # STEP 3: Check existing protectors
    $RecoveryProtector = $Volume.KeyProtector |
        Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword"
        } |
        Select-Object -First 1

    $TPMProtector = $Volume.KeyProtector |
        Where-Object {
            $_.KeyProtectorType -eq "Tpm"
        } |
        Select-Object -First 1

    # Create Recovery Password only if missing
    if (-not $RecoveryProtector) {

        Add-BitLockerKeyProtector `
            -MountPoint "C:" `
            -RecoveryPasswordProtector `
            -ErrorAction Stop | Out-Null

        $Volume = Get-BitLockerVolume -MountPoint "C:"

        $RecoveryProtector = $Volume.KeyProtector |
            Where-Object {
                $_.KeyProtectorType -eq "RecoveryPassword"
            } |
            Select-Object -First 1
    }

    if (-not $RecoveryProtector -or
        [string]::IsNullOrWhiteSpace($RecoveryProtector.RecoveryPassword)) {
        throw "Recovery Password protector is not available."
    }

    # Do not create duplicate TPM protectors
    if (-not $TPMProtector) {
        throw "Existing TPM protector is missing. No encryption started."
    }

    # STEP 4: Save Recovery Key locally
    $Folder = "C:\Temp"

    New-Item -Path $Folder -ItemType Directory -Force | Out-Null

    $KeyFile = Join-Path $Folder (
        "BitLocker-Recovery-{0}.txt" -f $env:COMPUTERNAME
    )

    $KeyContent = @"
ComputerName: $env:COMPUTERNAME
Drive: C:
Recovery Password: $($RecoveryProtector.RecoveryPassword)
Protector ID: $($RecoveryProtector.KeyProtectorId)
Generated UTC: $([DateTime]::UtcNow.ToString("yyyy-MM-dd HH:mm:ss"))
"@

    Set-Content -Path $KeyFile `
        -Value $KeyContent `
        -Encoding UTF8 `
        -Force

    # Restrict Recovery Key file permissions
    & icacls.exe $KeyFile /inheritance:r /grant:r `
        "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Failed to secure the Recovery Key file."
    }

    if (-not (Test-Path $KeyFile) -or
        (Get-Item $KeyFile).Length -le 0) {
        throw "Recovery Key file is missing or empty."
    }

    # STEP 5: Start BitLocker using the manually tested command
    if ($Status -eq "FullyDecrypted") {

        & "$env:SystemRoot\System32\manage-bde.exe" `
            -on C: `
            -usedspaceonly `
            -em aes256 `
            -skiphardwaretest *> $null

        $ExitCode = $LASTEXITCODE

        if ($ExitCode -ne 0) {
            throw "manage-bde failed. Exit code: $ExitCode"
        }

        $Message = "BitLocker encryption command submitted successfully."
    }
    elseif ($Status -eq "EncryptionInProgress") {

        $Message = "Encryption is already in progress. No duplicate command executed."
    }
    elseif ($Status -eq "FullyEncrypted") {

        $Message = "Drive is already fully encrypted."
    }
    else {
        throw "Unexpected BitLocker status: $Status"
    }

    # STEP 6: Read updated encryption status
    Start-Sleep -Seconds 5

    $FinalVolume = Get-BitLockerVolume -MountPoint "C:"

    $Output = [PSCustomObject]@{
        Status               = "Success"
        ComputerName         = $env:COMPUTERNAME
        VolumeStatus         = [string]$FinalVolume.VolumeStatus
        ProtectionStatus     = [string]$FinalVolume.ProtectionStatus
        EncryptionPercentage = $FinalVolume.EncryptionPercentage
        RecoveryFileCreated  = (Test-Path $KeyFile)
        Message              = $Message
    }

    Write-Output ("RESULT_JSON=" + ($Output | ConvertTo-Json -Compress))
}
catch {
    $Output = [PSCustomObject]@{
        Status       = "Failed"
        ComputerName = $env:COMPUTERNAME
        Error        = $_.Exception.Message
    }

    Write-Output ("RESULT_JSON=" + ($Output | ConvertTo-Json -Compress))
    exit 1
}
'@

    # STEP 7: Execute inside Azure VM
    $RunResult = Invoke-AzVMRunCommand `
        -ResourceGroupName $ResourceGroupName `
        -VMName $VMName `
        -CommandId "RunPowerShellScript" `
        -ScriptString $GuestScript `
        -ErrorAction Stop

    # STEP 8: Read and validate guest result
    $FoundResult = $false

    foreach ($Entry in $RunResult.Value) {

        $MessageText = [string]$Entry.Message

        $Match = [regex]::Match(
            $MessageText,
            'RESULT_JSON=(\{[^\r\n]*\})'
        )

        if ($Match.Success) {

            $FoundResult = $true
            $GuestResult = $Match.Groups[1].Value |
                ConvertFrom-Json

            if ($GuestResult.Status -ne "Success") {
                throw ("Guest VM failed: " + $GuestResult.Error)
            }

            Write-Output (
                $GuestResult | ConvertTo-Json -Compress
            )
        }
    }

    if (-not $FoundResult) {
        throw "No valid result received from the target VM. Check VM Run Command and job errors."
    }
}
catch {
    Write-Error ("Runbook failed: " + $_.Exception.Message)
    throw
}
