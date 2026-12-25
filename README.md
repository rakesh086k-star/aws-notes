
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

Write-Output "Connecting to Azure Managed Identity..."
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
        throw "Unexpected BitLocker state: $($Volume.VolumeStatus)"
    }

    # Check existing Recovery Password protector.
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    $Recovery = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    if (-not $Recovery) {
        Write-Output "Adding missing Recovery Password protector..."
        Add-BitLockerKeyProtector `
            -MountPoint $Drive `
            -RecoveryPasswordProtector `
            -ErrorAction Stop | Out-Null
    }
    else {
        Write-Output "Existing Recovery Password protector found."
    }

    # Check existing TPM protector.
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    $TpmProtector = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "Tpm" } |
        Select-Object -First 1

    if (-not $TpmProtector) {
        Write-Output "Adding missing TPM protector..."
        Add-BitLockerKeyProtector `
            -MountPoint $Drive `
            -TpmProtector `
            -ErrorAction Stop | Out-Null
    }
    else {
        Write-Output "Existing TPM protector found. It will not be duplicated."
    }

    # Retrieve Recovery Password without printing it.
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    $Recovery = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    if (-not $Recovery) {
        throw "Recovery Password protector is missing."
    }

    $BdeOutput = (& manage-bde.exe -protectors -get $Drive 2>&1 | Out-String)

    $PasswordMatch = [regex]::Match(
        $BdeOutput,
        '(?<!\d)(?:\d{6}-){7}\d{6}(?!\d)'
    )

    if (-not $PasswordMatch.Success) {
        throw "Could not retrieve the Recovery Password from BitLocker."
    }

    $RecoveryPassword = $PasswordMatch.Value
    $RecoveryId = $Recovery.KeyProtectorId

    # Save the recovery key locally.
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

    # Start encryption through WMI.
    # EncryptionMethod 7 = XTS-AES 256.
    # EncryptionFlags 0 = Full-volume encryption.
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    if ($Volume.VolumeStatus -eq "FullyDecrypted") {
        Write-Output "Starting full-volume XTS-AES 256 encryption using existing protectors..."

        $WmiVolume = Get-CimInstance `
            -Namespace "root\CIMV2\Security\MicrosoftVolumeEncryption" `
            -ClassName Win32_EncryptableVolume `
            -Filter "DriveLetter='C:'" `
            -ErrorAction Stop

        if (-not $WmiVolume) {
            throw "BitLocker WMI volume instance was not found."
        }

        $EncryptResult = Invoke-CimMethod `
            -InputObject $WmiVolume `
            -MethodName Encrypt `
            -Arguments @{
                EncryptionMethod = [uint32]7
                EncryptionFlags  = [uint32]0
            } `
            -ErrorAction Stop

        if ($EncryptResult.ReturnValue -ne 0) {
            throw ("WMI encryption failed. ReturnValue: " + $EncryptResult.ReturnValue)
        }

        Write-Output "WMI encryption request accepted."
    }
    elseif ($Volume.VolumeStatus -eq "EncryptionInProgress") {
        Write-Output "Encryption is already running. No duplicate request sent."
    }
    else {
        Write-Output "Drive is already encrypted."
    }

    $Final = Get-BitLockerVolume -MountPoint $Drive

    Write-Output "Final BitLocker status:"
    Write-Output "Volume Status: $($Final.VolumeStatus)"
    Write-Output "Encryption Method: $($Final.EncryptionMethod)"
    Write-Output "Encryption Percentage: $($Final.EncryptionPercentage)"
    Write-Output "Protection Status: $($Final.ProtectionStatus)"
    Write-Output "Recovery File: $KeyFile"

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

Write-Output "Starting BitLocker operation on VM: $VMName"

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
    throw "BitLocker operation failed. Check the guest output."
}

Write-Output "Runbook completed successfully."
