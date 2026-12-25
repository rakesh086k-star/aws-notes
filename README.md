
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
    $KeyFile = Join-Path $Folder (
        "BitLocker-Recovery-" + $env:COMPUTERNAME + ".txt"
    )

    Write-Output "===== STEP 1: TPM VALIDATION ====="

    $Tpm = Get-Tpm

    if (-not ($Tpm.TpmPresent -and $Tpm.TpmReady -and
              $Tpm.TpmEnabled -and $Tpm.TpmActivated)) {
        throw "TPM is not ready. Encryption stopped."
    }

    Write-Output "TPM validation successful."

    Write-Output "===== STEP 2: ENCRYPTION POLICY ====="

    $PolicyPath = "HKLM:\SOFTWARE\Policies\Microsoft\FVE"

    if (-not (Test-Path $PolicyPath)) {
        New-Item -Path $PolicyPath -Force | Out-Null
    }

    # Match the verified successful AVD VM.
    New-ItemProperty -Path $PolicyPath `
        -Name "EncryptionMethod" `
        -PropertyType DWord -Value 1 -Force | Out-Null

    New-ItemProperty -Path $PolicyPath `
        -Name "EncryptionMethodWithXtsOs" `
        -PropertyType DWord -Value 7 -Force | Out-Null

    $Policy = Get-ItemProperty -Path $PolicyPath

    if ([int]$Policy.EncryptionMethod -ne 1 -or
        [int]$Policy.EncryptionMethodWithXtsOs -ne 7) {
        throw "XTS-AES 256 policy verification failed."
    }

    Write-Output "EncryptionMethod: $($Policy.EncryptionMethod)"
    Write-Output "EncryptionMethodWithXtsOs: $($Policy.EncryptionMethodWithXtsOs)"

    Write-Output "===== STEP 3: CHECK VOLUME ====="

    $Volume = Get-BitLockerVolume -MountPoint $Drive

    if ($Volume.VolumeStatus -eq "FullyEncrypted") {
        Write-Output "Drive is already fully encrypted."
    }
    elseif ($Volume.VolumeStatus -eq "EncryptionInProgress") {
        Write-Output "Encryption is already in progress."
    }
    elseif ($Volume.VolumeStatus -ne "FullyDecrypted") {
        throw "Unexpected volume state: $($Volume.VolumeStatus)"
    }

    Write-Output "===== STEP 4: KEY PROTECTORS ====="

    $Volume = Get-BitLockerVolume -MountPoint $Drive

    $Recovery = @($Volume.KeyProtector | Where-Object {
        $_.KeyProtectorType -eq "RecoveryPassword"
    })

    if ($Recovery.Count -eq 0) {
        Write-Output "Creating Recovery Password protector..."

        Add-BitLockerKeyProtector `
            -MountPoint $Drive `
            -RecoveryPasswordProtector `
            -ErrorAction Stop | Out-Null
    }
    else {
        Write-Output "Existing Recovery Password protector found."
    }

    $Volume = Get-BitLockerVolume -MountPoint $Drive

    $TpmProtector = @($Volume.KeyProtector | Where-Object {
        $_.KeyProtectorType -eq "Tpm"
    })

    if ($TpmProtector.Count -eq 0) {
        Write-Output "Creating TPM protector..."

        Add-BitLockerKeyProtector `
            -MountPoint $Drive `
            -TpmProtector `
            -ErrorAction Stop | Out-Null
    }
    else {
        Write-Output "Existing TPM protector found."
    }

    Write-Output "===== STEP 5: SAVE RECOVERY KEY ====="

    if (-not (Test-Path $Folder)) {
        New-Item -Path $Folder -ItemType Directory -Force | Out-Null
    }

    $Volume = Get-BitLockerVolume -MountPoint $Drive

    $Recovery = @($Volume.KeyProtector | Where-Object {
        $_.KeyProtectorType -eq "RecoveryPassword"
    })

    if ($Recovery.Count -eq 0) {
        throw "Recovery Password protector missing."
    }

    if (Test-Path $KeyFile) {
        throw "Recovery file already exists. Stopping to avoid overwriting it."
    }

    $RecoveryId = $Recovery[0].KeyProtectorId

    $BdeOutput = (& manage-bde.exe -protectors -get $Drive -id $RecoveryId 2>&1 | Out-String)

    $PasswordMatch = [regex]::Match(
        $BdeOutput,
        '(?<!\d)(?:\d{6}-){7}\d{6}(?!\d)'
    )

    if (-not $PasswordMatch.Success) {
        throw "Could not retrieve the Recovery Password for the selected protector."
    }

    $RecoveryPassword = $PasswordMatch.Value

    @(
        "ComputerName: $env:COMPUTERNAME"
        "Drive: $Drive"
        "KeyProtectorId: $RecoveryId"
        "RecoveryPassword: $RecoveryPassword"
        "CreatedUTC: $((Get-Date).ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss'))"
    ) | Set-Content -Path $KeyFile -Encoding ASCII -Force

    & icacls.exe $KeyFile /inheritance:r /grant:r `
        "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Recovery file ACL configuration failed."
    }

    Write-Output "Recovery key file created and permissions restricted."
    Write-Output "Recovery file path: $KeyFile"

    Write-Output "===== STEP 6: START FULL ENCRYPTION ====="

    $Volume = Get-BitLockerVolume -MountPoint $Drive

    if ($Volume.VolumeStatus -eq "FullyDecrypted") {

        $WmiVolume = Get-CimInstance `
            -Namespace "root\CIMV2\Security\MicrosoftVolumeEncryption" `
            -ClassName Win32_EncryptableVolume `
            -Filter "DriveLetter='C:'" `
            -ErrorAction Stop

        if (-not $WmiVolume) {
            throw "BitLocker WMI volume not found."
        }

        $EncryptResult = Invoke-CimMethod `
            -InputObject $WmiVolume `
            -MethodName Encrypt `
            -Arguments @{
                EncryptionMethod = [uint32]7
                EncryptionFlags  = [uint32]0
            } `
            -ErrorAction Stop

        if ([uint32]$EncryptResult.ReturnValue -ne 0) {
            $Code = [uint32]$EncryptResult.ReturnValue
            throw ("Encryption failed. ReturnValue: " +
                ("0x{0:X8}" -f $Code))
        }

        Write-Output "Full-volume XTS-AES 256 encryption request accepted."
    }
    elseif ($Volume.VolumeStatus -eq "EncryptionInProgress") {
        Write-Output "Encryption is already in progress."
    }
    else {
        Write-Output "Drive is already encrypted."
    }

    Write-Output "===== STEP 7: CURRENT STATUS ====="

    $Final = Get-BitLockerVolume -MountPoint $Drive

    Write-Output "Volume Status: $($Final.VolumeStatus)"
    Write-Output "Encryption Method: $($Final.EncryptionMethod)"
    Write-Output "Encryption Percentage: $($Final.EncryptionPercentage)"
    Write-Output "Protection Status: $($Final.ProtectionStatus)"

    Write-Output "BITLOCKER_RESULT=SUCCESS"
}
catch {
    Write-Output "BITLOCKER_RESULT=FAILED"
    Write-Output ("ERROR: " + $_.Exception.Message)
    exit 1
}
'@

Write-Output "Starting BitLocker setup on fresh AVD VM: $VMName"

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

if ($Messages -match "BITLOCKER_RESULT=FAILED") {
    throw "BitLocker setup failed. Check guest output."
}

if (-not ($Messages -match "BITLOCKER_RESULT=SUCCESS")) {
    throw "No success confirmation received from VM."
}

Write-Output "BitLocker setup request completed."
