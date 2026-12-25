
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
    $PolicyPath = "HKLM:\SOFTWARE\Policies\Microsoft\FVE"
    $KeyFile = "C:\Temp\BitLocker-Recovery-$env:COMPUTERNAME.txt"

    Write-Output "===== STEP 1: CHECK TPM ====="

    $Tpm = Get-Tpm

    if (-not ($Tpm.TpmPresent -and $Tpm.TpmReady -and
              $Tpm.TpmEnabled -and $Tpm.TpmActivated)) {
        throw "TPM is not ready. Encryption stopped."
    }

    Write-Output "TPM validation successful."

    Write-Output "===== STEP 2: CHECK EXISTING PROTECTORS ====="

    $Volume = Get-BitLockerVolume -MountPoint $Drive
    $Protectors = @($Volume.KeyProtector)

    $Recovery = @($Protectors | Where-Object {
        $_.KeyProtectorType -eq "RecoveryPassword"
    })

    $TpmProtector = @($Protectors | Where-Object {
        $_.KeyProtectorType -eq "Tpm"
    })

    if ($Recovery.Count -lt 1) {
        throw "Recovery Password protector missing. No protector will be deleted."
    }

    if ($TpmProtector.Count -lt 1) {
        throw "TPM protector missing. No protector will be deleted."
    }

    Write-Output "Recovery Password protectors found: $($Recovery.Count)"
    Write-Output "TPM protectors found: $($TpmProtector.Count)"

    if (-not (Test-Path $KeyFile)) {
        throw "Existing recovery key file is missing. Encryption stopped."
    }

    Write-Output "Existing recovery key file found. It will not be overwritten."

    Write-Output "===== STEP 3: SET XTS-AES 256 POLICY ====="

    if (-not (Test-Path $PolicyPath)) {
        New-Item -Path $PolicyPath -Force | Out-Null
    }

    # Match the successful test VM:
    # EncryptionMethod = 1
    # EncryptionMethodWithXtsOs = 7

    New-ItemProperty `
        -Path $PolicyPath `
        -Name "EncryptionMethod" `
        -PropertyType DWord `
        -Value 1 `
        -Force | Out-Null

    New-ItemProperty `
        -Path $PolicyPath `
        -Name "EncryptionMethodWithXtsOs" `
        -PropertyType DWord `
        -Value 7 `
        -Force | Out-Null

    $Policy = Get-ItemProperty -Path $PolicyPath

    Write-Output "EncryptionMethod: $($Policy.EncryptionMethod)"
    Write-Output "EncryptionMethodWithXtsOs: $($Policy.EncryptionMethodWithXtsOs)"

    if ([int]$Policy.EncryptionMethod -ne 1 -or
        [int]$Policy.EncryptionMethodWithXtsOs -ne 7) {
        throw "XTS-AES 256 policy verification failed."
    }

    Write-Output "Policy verification successful."

    Write-Output "===== STEP 4: CHECK ENCRYPTION STATUS ====="

    $Volume = Get-BitLockerVolume -MountPoint $Drive

    if ($Volume.VolumeStatus -eq "FullyEncrypted") {
        Write-Output "Drive is already fully encrypted."
    }
    elseif ($Volume.VolumeStatus -eq "EncryptionInProgress") {
        Write-Output "Encryption is already in progress."
    }
    elseif ($Volume.VolumeStatus -eq "FullyDecrypted") {

        Write-Output "Starting full-volume XTS-AES 256 encryption..."

        $WmiVolume = Get-CimInstance `
            -Namespace "root\CIMV2\Security\MicrosoftVolumeEncryption" `
            -ClassName Win32_EncryptableVolume `
            -Filter "DriveLetter='C:'" `
            -ErrorAction Stop

        if (-not $WmiVolume) {
            throw "BitLocker WMI volume instance not found."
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
            $HexCode = "0x{0:X8}" -f $Code
            throw "Encryption request rejected. ReturnValue=$Code ($HexCode)"
        }

        Write-Output "Encryption request accepted successfully."
    }
    else {
        throw "Unexpected BitLocker state: $($Volume.VolumeStatus)"
    }

    Write-Output "===== STEP 5: FINAL STATUS ====="

    Start-Sleep -Seconds 5

    $Final = Get-BitLockerVolume -MountPoint $Drive

    Write-Output "Volume Status: $($Final.VolumeStatus)"
    Write-Output "Encryption Method: $($Final.EncryptionMethod)"
    Write-Output "Encryption Percentage: $($Final.EncryptionPercentage)"
    Write-Output "Protection Status: $($Final.ProtectionStatus)"

    Write-Output "Recovery file: $KeyFile"

    Write-Output "BITLOCKER_RESULT=SUCCESS"
}
catch {
    Write-Output "BITLOCKER_RESULT=FAILED"
    Write-Output ("ERROR: " + $_.Exception.Message)
    exit 1
}
'@

Write-Output "Starting corrective BitLocker operation on $VMName..."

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
    throw "Corrective operation failed. Check guest output."
}

if (-not ($Messages -match "BITLOCKER_RESULT=SUCCESS")) {
    throw "No success confirmation received from the VM."
}

Write-Output "Corrective Runbook completed."
