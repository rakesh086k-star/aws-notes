
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

try {
    # 1. Connect to Azure
    Import-Module Az.Accounts -ErrorAction Stop
    Import-Module Az.Compute -ErrorAction Stop

    Connect-AzAccount -Identity -ErrorAction Stop | Out-Null

    # 2. Guest VM script
    $GuestScript = @'
$ErrorActionPreference = "Stop"

try {
    # Validate TPM
    $TPM = Get-Tpm

    if (-not $TPM.TpmPresent -or -not $TPM.TpmReady) {
        throw "TPM is not present or not ready."
    }

    # Read C drive BitLocker status
    $Volume = Get-BitLockerVolume -MountPoint "C:" -ErrorAction Stop
    $CurrentStatus = [string]$Volume.VolumeStatus

    # Check existing protectors
    $RecoveryProtector = $Volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    $TPMProtector = $Volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "Tpm" } |
        Select-Object -First 1

    # Add Recovery Password protector only if missing
    if (-not $RecoveryProtector) {
        Add-BitLockerKeyProtector `
            -MountPoint "C:" `
            -RecoveryPasswordProtector `
            -ErrorAction Stop | Out-Null

        $Volume = Get-BitLockerVolume -MountPoint "C:"

        $RecoveryProtector = $Volume.KeyProtector |
            Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
            Select-Object -First 1
    }

    if (-not $RecoveryProtector -or
        [string]::IsNullOrWhiteSpace($RecoveryProtector.RecoveryPassword)) {
        throw "Recovery Password protector is not available."
    }

    # Do not create another TPM protector
    if (-not $TPMProtector) {
        throw "TPM protector is missing. No encryption started."
    }

    # Create recovery key file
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

    Set-Content -Path $KeyFile -Value $KeyContent -Encoding UTF8 -Force

    # Restrict file permissions to SYSTEM and Administrators
    & icacls.exe $KeyFile /inheritance:r /grant:r `
        "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Failed to set Recovery Key file permissions."
    }

    if (-not (Test-Path $KeyFile) -or
        (Get-Item $KeyFile).Length -le 0) {
        throw "Recovery Key file was not created correctly."
    }

    # Start encryption only when fully decrypted
    if ($CurrentStatus -eq "FullyDecrypted") {

        $ManageBde = "$env:SystemRoot\System32\manage-bde.exe"

        $StdOut = "C:\Temp\BitLocker-Enable-Output.txt"
        $StdErr = "C:\Temp\BitLocker-Enable-Error.txt"

        # Same command tested manually on the VM
        $Process = Start-Process `
            -FilePath $ManageBde `
            -ArgumentList "-on C: -usedspaceonly -em aes256 -skiphardwaretest" `
            -Wait `
            -PassThru `
            -NoNewWindow `
            -RedirectStandardOutput $StdOut `
            -RedirectStandardError $StdErr

        $BdeExitCode = $Process.ExitCode

        if ($BdeExitCode -ne 0) {
            $Details = ""

            if (Test-Path $StdOut) {
                $Details += Get-Content $StdOut -Raw
            }

            if (Test-Path $StdErr) {
                $Details += Get-Content $StdErr -Raw
            }

            throw "manage-bde failed. Exit code: $BdeExitCode. Details: $Details"
        }

        $Message = "BitLocker enable command completed successfully."
    }
    elseif ($CurrentStatus -eq "EncryptionInProgress") {
        $Message = "Encryption is already in progress. No new command executed."
    }
    elseif ($CurrentStatus -eq "FullyEncrypted") {
        $Message = "Drive is already fully encrypted."
    }
    else {
        throw "Unexpected BitLocker volume status: $CurrentStatus"
    }

    # Read final status
    Start-Sleep -Seconds 5

    $FinalVolume = Get-BitLockerVolume -MountPoint "C:"

    $Result = [PSCustomObject]@{
        Status               = "Success"
        ComputerName         = $env:COMPUTERNAME
        VolumeStatus         = [string]$FinalVolume.VolumeStatus
        ProtectionStatus     = [string]$FinalVolume.ProtectionStatus
        EncryptionPercentage = $FinalVolume.EncryptionPercentage
        RecoveryFileCreated  = (Test-Path $KeyFile)
        Message              = $Message
    }

    Write-Output ("RESULT_JSON=" + ($Result | ConvertTo-Json -Compress))
}
catch {
    $Result = [PSCustomObject]@{
        Status       = "Failed"
        ComputerName = $env:COMPUTERNAME
        Error        = $_.Exception.Message
    }

    Write-Output ("RESULT_JSON=" + ($Result | ConvertTo-Json -Compress))
    exit 1
}
'@

    # 3. Execute script inside Azure VM
    $RunResult = Invoke-AzVMRunCommand `
        -ResourceGroupName $ResourceGroupName `
        -VMName $VMName `
        -CommandId "RunPowerShellScript" `
        -ScriptString $GuestScript `
        -ErrorAction Stop

    # 4. Read guest execution result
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

            Write-Output ($GuestResult | ConvertTo-Json -Compress)
        }
    }

    if (-not $FoundResult) {
        throw "No valid result received from VM. Check VM Run Command and VM Agent."
    }
}
catch {
    Write-Error ("Runbook failed: " + $_.Exception.Message)
    throw
}
