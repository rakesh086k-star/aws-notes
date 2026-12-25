
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

Connect-AzAccount -Identity | Out-Null
Write-Output "Azure Managed Identity authentication successful."

$GuestScript = @'
$ErrorActionPreference = "Stop"

try {
    Import-Module BitLocker -ErrorAction Stop

    $Drive = "C:"
    $Folder = "C:\Temp"
    $KeyFile = Join-Path $Folder ("BitLocker-Recovery-" + $env:COMPUTERNAME + ".txt")

    Write-Output "Checking TPM readiness..."
    $Tpm = Get-Tpm

    if (-not $Tpm.TpmPresent -or -not $Tpm.TpmReady) {
        throw "TPM is not present or not ready."
    }

    if (-not (Test-Path $Folder)) {
        New-Item -Path $Folder -ItemType Directory -Force | Out-Null
    }

    $Volume = Get-BitLockerVolume -MountPoint $Drive
    $EnableResult = $null

    if ($Volume.VolumeStatus -eq "FullyDecrypted") {
        Write-Output "Starting full-volume XTS-AES 256 encryption with Recovery Password protector..."

        # This creates the Recovery Password protector and starts encryption.
        # UsedSpaceOnly is intentionally omitted for full-volume encryption.
        $EnableResult = Enable-BitLocker `
            -MountPoint $Drive `
            -EncryptionMethod XtsAes256 `
            -RecoveryPasswordProtector `
            -SkipHardwareTest `
            -ErrorAction Stop
    }
    elseif ($Volume.VolumeStatus -eq "EncryptionInProgress" -or
            $Volume.VolumeStatus -eq "FullyEncrypted") {
        Write-Output "Drive is already encrypted or encryption is in progress."
    }
    else {
        throw "Unexpected BitLocker state: $($Volume.VolumeStatus)"
    }

    # Obtain the Recovery Password from the BitLocker volume object.
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    $RecoveryProtector = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    $RecoveryPassword = $null
    $ProtectorId = $null

    if ($EnableResult) {
        $ReturnedProtector = @($EnableResult.KeyProtector) |
            Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
            Select-Object -First 1

        if ($ReturnedProtector) {
            $RecoveryPassword = $ReturnedProtector.RecoveryPassword
            $ProtectorId = $ReturnedProtector.KeyProtectorId
        }
    }

    if (-not $RecoveryPassword -and $RecoveryProtector) {
        $RecoveryPassword = $RecoveryProtector.RecoveryPassword
        $ProtectorId = $RecoveryProtector.KeyProtectorId
    }

    # Fallback: read the password from manage-bde output.
    if (-not $RecoveryPassword) {
        $BdeOutput = (& manage-bde.exe -protectors -get $Drive 2>&1 | Out-String)
        $PasswordMatch = [regex]::Match(
            $BdeOutput,
            '(?<!\d)(?:\d{6}-){7}\d{6}(?!\d)'
        )

        if ($PasswordMatch.Success) {
            $RecoveryPassword = $PasswordMatch.Value
        }
    }

    if (-not $RecoveryPassword) {
        throw "Could not retrieve the Recovery Password. Check BitLocker protector output."
    }

    if (-not $ProtectorId -and $RecoveryProtector) {
        $ProtectorId = $RecoveryProtector.KeyProtectorId
    }

    if (-not $ProtectorId) {
        $ProtectorId = "Check BitLocker protector list"
    }

    # Save recovery details locally. Never print the password in job output.
    @(
        "ComputerName: $env:COMPUTERNAME"
        "Drive: $Drive"
        "KeyProtectorId: $ProtectorId"
        "RecoveryPassword: $RecoveryPassword"
        "CreatedUTC: $((Get-Date).ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss'))"
    ) | Set-Content -Path $KeyFile -Encoding ASCII -Force

    # Restrict access to SYSTEM and local Administrators.
    & icacls.exe $KeyFile /inheritance:r /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Failed to set recovery file permissions."
    }

    Write-Output "Recovery key file saved and permissions restricted."
    Write-Output "Recovery file: $KeyFile"

    # Add TPM protector separately, only if it is missing.
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    $TpmProtector = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "Tpm" } |
        Select-Object -First 1

    if (-not $TpmProtector) {
        Write-Output "Adding TPM protector..."
        Add-BitLockerKeyProtector `
            -MountPoint $Drive `
            -TpmProtector `
            -ErrorAction Stop | Out-Null
    }
    else {
        Write-Output "TPM protector already exists. No duplicate added."
    }

    $Final = Get-BitLockerVolume -MountPoint $Drive

    Write-Output "Final BitLocker status:"
    Write-Output "Volume Status: $($Final.VolumeStatus)"
    Write-Output "Encryption Method: $($Final.EncryptionMethod)"
    Write-Output "Encryption Percentage: $($Final.EncryptionPercentage)"
    Write-Output "Protection Status: $($Final.ProtectionStatus)"
    Write-Output "Recovery file: $KeyFile"

    Write-Output "BITLOCKER_RESULT=SUCCESS"
}
catch {
    Write-Output ("BITLOCKER_RESULT=FAILED: " + $_.Exception.Message)
    exit 1
}
'@

Write-Output "Starting BitLocker operation on $VMName..."

$Result = Invoke-AzVMRunCommand `
    -ResourceGroupName $ResourceGroupName `
    -VMName $VMName `
    -CommandId "RunPowerShellScript" `
    -ScriptString $GuestScript `
    -ErrorAction Stop

$Messages = @($Result.Value | ForEach-Object { $_.Message })

foreach ($Message in $Messages) {
    if ($Message) {
        Write-Output $Message
    }
}

$Failed = $Messages | Where-Object { $_ -match "BITLOCKER_RESULT=FAILED" }
$Succeeded = $Messages | Where-Object { $_ -match "BITLOCKER_RESULT=SUCCESS" }

if ($Failed -or -not $Succeeded) {
    throw "Guest BitLocker operation did not confirm success. Review the VM Run Command output."
}

Write-Output "Runbook completed successfully."
