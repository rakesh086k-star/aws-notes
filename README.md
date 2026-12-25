
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

Write-Output "Connecting to Azure Managed Identity..."
Connect-AzAccount -Identity | Out-Null

$GuestScript = @'
$ErrorActionPreference = "Stop"

try {
    Import-Module BitLocker -ErrorAction Stop

    $Drive = "C:"
    $Folder = "C:\Temp"
    $KeyFile = Join-Path $Folder ("BitLocker-Recovery-" + $env:COMPUTERNAME + ".txt")

    Write-Output "Checking TPM..."
    $Tpm = Get-Tpm

    if (-not $Tpm.TpmPresent -or -not $Tpm.TpmReady) {
        throw "TPM is not present or not ready."
    }

    if (-not (Test-Path $Folder)) {
        New-Item -Path $Folder -ItemType Directory -Force | Out-Null
    }

    $Volume = Get-BitLockerVolume -MountPoint $Drive

    if ($Volume.VolumeStatus -eq "FullyEncrypted") {
        Write-Output "Drive is already fully encrypted."
    }
    elseif ($Volume.VolumeStatus -eq "EncryptionInProgress") {
        Write-Output "Encryption is already in progress."
    }
    elseif ($Volume.VolumeStatus -ne "FullyDecrypted") {
        throw "Unexpected volume status: $($Volume.VolumeStatus)"
    }

    # Ensure a Recovery Password protector exists.
    $RecoveryProtector = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    if (-not $RecoveryProtector) {
        Write-Output "Creating Recovery Password protector..."
        Add-BitLockerKeyProtector -MountPoint $Drive -RecoveryPasswordProtector | Out-Null
    }
    else {
        Write-Output "Existing Recovery Password protector found."
    }

    # Read protector details from BitLocker.
    $Volume = Get-BitLockerVolume -MountPoint $Drive
    $RecoveryProtector = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    if (-not $RecoveryProtector) {
        throw "Recovery Password protector was not found."
    }

    $BdeOutput = (& manage-bde.exe -protectors -get $Drive 2>&1 | Out-String)

    $PasswordMatch = [regex]::Match(
        $BdeOutput,
        '(?<!\d)(?:\d{6}-){7}\d{6}(?!\d)'
    )

    if (-not $PasswordMatch.Success) {
        throw "Unable to retrieve the Recovery Password from BitLocker."
    }

    $RecoveryPassword = $PasswordMatch.Value
    $ProtectorId = $RecoveryProtector.KeyProtectorId

    # Save recovery details locally.
    @(
        "ComputerName: $env:COMPUTERNAME"
        "Drive: $Drive"
        "KeyProtectorId: $ProtectorId"
        "RecoveryPassword: $RecoveryPassword"
        "CreatedUTC: $((Get-Date).ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss'))"
    ) | Set-Content -Path $KeyFile -Encoding ASCII -Force

    # Restrict file access to SYSTEM and local Administrators.
    & icacls.exe $KeyFile /inheritance:r /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Could not apply recovery file permissions."
    }

    if (-not (Test-Path $KeyFile)) {
        throw "Recovery key file was not created."
    }

    Write-Output "Recovery key file created successfully."
    Write-Output "File path: $KeyFile"

    # Enable full-volume XTS-AES 256 encryption.
    if ($Volume.VolumeStatus -eq "FullyDecrypted") {
        Write-Output "Starting XTS-AES 256 full-volume encryption..."

        Enable-BitLocker `
            -MountPoint $Drive `
            -EncryptionMethod XtsAes256 `
            -TpmProtector `
            -SkipHardwareTest `
            -ErrorAction Stop | Out-Null
    }

    # Ensure Recovery Password protector remains present.
    $Volume = Get-BitLockerVolume -MountPoint $Drive
    $RecoveryExists = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" }

    if (-not $RecoveryExists) {
        Add-BitLockerKeyProtector -MountPoint $Drive -RecoveryPasswordProtector | Out-Null
    }

    # Ensure TPM protector is present without deleting any protector.
    $Volume = Get-BitLockerVolume -MountPoint $Drive
    $TpmExists = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "Tpm" }

    if (-not $TpmExists) {
        Add-BitLockerKeyProtector -MountPoint $Drive -TpmProtector | Out-Null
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

Write-Output "Running BitLocker operation on $VMName..."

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
    throw "BitLocker operation failed. Review the VM Run Command output."
}

Write-Output "Runbook completed successfully."
