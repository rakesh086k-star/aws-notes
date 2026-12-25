
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

Connect-AzAccount -Identity | Out-Null
Write-Output "Azure authentication successful."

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
        throw "TPM is not present or ready."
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
        throw "Unexpected BitLocker state: $($Volume.VolumeStatus)"
    }

    # Create or reuse Recovery Password protector.
    $Recovery = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    $RecoveryPassword = $null
    $RecoveryId = $null

    if (-not $Recovery) {
        Write-Output "Adding Recovery Password protector..."

        $AddedRecovery = Add-BitLockerKeyProtector `
            -MountPoint $Drive `
            -RecoveryPasswordProtector `
            -ErrorAction Stop

        $Recovery = @($AddedRecovery.KeyProtector) |
            Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
            Select-Object -First 1
    }

    if ($Recovery) {
        $RecoveryPassword = $Recovery.RecoveryPassword
        $RecoveryId = $Recovery.KeyProtectorId
    }

    # Fallback to manage-bde output if password is not returned.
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
        throw "Recovery Password could not be retrieved."
    }

    if (-not $RecoveryId) {
        $RecoveryId = "Check manage-bde protector list"
    }

    # Save recovery information locally.
    @(
        "ComputerName: $env:COMPUTERNAME"
        "Drive: $Drive"
        "KeyProtectorId: $RecoveryId"
        "RecoveryPassword: $RecoveryPassword"
        "CreatedUTC: $((Get-Date).ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss'))"
    ) | Set-Content -Path $KeyFile -Encoding ASCII -Force

    & icacls.exe $KeyFile /inheritance:r /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Failed to restrict recovery file permissions."
    }

    Write-Output "Recovery key file saved: $KeyFile"

    # Start encryption using TPM protector.
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    if ($Volume.VolumeStatus -eq "FullyDecrypted") {
        Write-Output "Starting full-volume XTS-AES 256 encryption using TPM..."

        Enable-BitLocker `
            -MountPoint $Drive `
            -EncryptionMethod XtsAes256 `
            -TpmProtector `
            -SkipHardwareTest `
            -ErrorAction Stop | Out-Null
    }

    # Ensure recovery and TPM protectors are present.
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    $RecoveryExists = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" }

    if (-not $RecoveryExists) {
        throw "Recovery Password protector is missing after encryption start."
    }

    $TpmExists = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "Tpm" }

    if (-not $TpmExists) {
        Add-BitLockerKeyProtector `
            -MountPoint $Drive `
            -TpmProtector `
            -ErrorAction Stop | Out-Null
    }

    $Final = Get-BitLockerVolume -MountPoint $Drive

    Write-Output "Final status:"
    Write-Output "Volume: $($Final.VolumeStatus)"
    Write-Output "Method: $($Final.EncryptionMethod)"
    Write-Output "Progress: $($Final.EncryptionPercentage)%"
    Write-Output "Protection: $($Final.ProtectionStatus)"
    Write-Output "Recovery file: $KeyFile"

    Write-Output "BITLOCKER_RESULT=SUCCESS"
}
catch {
    Write-Output "BITLOCKER_RESULT=FAILED"
    Write-Output ("ERROR: " + $_.Exception.Message)
    Write-Output ("ERROR TYPE: " + $_.Exception.GetType().FullName)
    Write-Output ("STACK: " + $_.ScriptStackTrace)
    exit 1
}
'@

Write-Output "Starting BitLocker on $VMName"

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

$Failed = $Messages | Where-Object {
    $_ -match "BITLOCKER_RESULT=FAILED"
}

$Succeeded = $Messages | Where-Object {
    $_ -match "BITLOCKER_RESULT=SUCCESS"
}

if ($Failed -or -not $Succeeded) {
    throw "Guest BitLocker operation failed. Review the output above."
}

Write-Output "Runbook completed successfully."
