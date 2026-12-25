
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
Write-Output "Starting READ-ONLY validation on $VMName..."

$GuestScript = @'
$ErrorActionPreference = "Stop"

try {
    Import-Module BitLocker -ErrorAction Stop

    $Drive = "C:"
    $KeyFile = Join-Path "C:\Temp" (
        "BitLocker-Recovery-" + $env:COMPUTERNAME + ".txt"
    )

    Write-Output "===================================="
    Write-Output "1. TPM VALIDATION"
    Write-Output "===================================="

    $Tpm = Get-Tpm

    Write-Output "TPM Present   : $($Tpm.TpmPresent)"
    Write-Output "TPM Ready     : $($Tpm.TpmReady)"
    Write-Output "TPM Enabled   : $($Tpm.TpmEnabled)"
    Write-Output "TPM Activated : $($Tpm.TpmActivated)"

    Write-Output "===================================="
    Write-Output "2. BITLOCKER VOLUME STATUS"
    Write-Output "===================================="

    $Volume = Get-BitLockerVolume -MountPoint $Drive

    Write-Output "Volume Status         : $($Volume.VolumeStatus)"
    Write-Output "Encryption Method     : $($Volume.EncryptionMethod)"
    Write-Output "Encryption Percentage : $($Volume.EncryptionPercentage)"
    Write-Output "Protection Status     : $($Volume.ProtectionStatus)"
    Write-Output "Lock Status           : $($Volume.LockStatus)"

    Write-Output "===================================="
    Write-Output "3. KEY PROTECTOR VALIDATION"
    Write-Output "===================================="

    $Protectors = @($Volume.KeyProtector)

    $Recovery = @($Protectors | Where-Object {
        $_.KeyProtectorType -eq "RecoveryPassword"
    })

    $TpmProtector = @($Protectors | Where-Object {
        $_.KeyProtectorType -eq "Tpm"
    })

    Write-Output "Recovery Password Protector Count: $($Recovery.Count)"
    Write-Output "TPM Protector Count              : $($TpmProtector.Count)"

    foreach ($Protector in $Protectors) {
        Write-Output "Protector Type: $($Protector.KeyProtectorType)"
        Write-Output "Protector ID  : $($Protector.KeyProtectorId)"
    }

    Write-Output "===================================="
    Write-Output "4. BITLOCKER POLICY VALIDATION"
    Write-Output "===================================="

    $PolicyPath = "HKLM:\SOFTWARE\Policies\Microsoft\FVE"

    if (Test-Path $PolicyPath) {
        $Policy = Get-ItemProperty -Path $PolicyPath

        Write-Output "EncryptionMethod: $($Policy.EncryptionMethod)"

        if ($null -eq $Policy.EncryptionMethodWithXtsOs) {
            Write-Output "EncryptionMethodWithXtsOs: NOT CONFIGURED"
        }
        else {
            Write-Output "EncryptionMethodWithXtsOs: $($Policy.EncryptionMethodWithXtsOs)"
        }
    }
    else {
        Write-Output "BitLocker FVE policy registry key not found."
    }

    Write-Output "===================================="
    Write-Output "5. WMI ENCRYPTION METHOD"
    Write-Output "===================================="

    $WmiVolume = Get-CimInstance `
        -Namespace "root\CIMV2\Security\MicrosoftVolumeEncryption" `
        -ClassName Win32_EncryptableVolume `
        -Filter "DriveLetter='C:'" `
        -ErrorAction Stop

    if ($WmiVolume) {
        $WmiResult = Invoke-CimMethod `
            -InputObject $WmiVolume `
            -MethodName GetEncryptionMethod `
            -ErrorAction Stop

        Write-Output "WMI Encryption Method: $($WmiResult.EncryptionMethod)"
        Write-Output "WMI Return Value     : $($WmiResult.ReturnValue)"
    }
    else {
        Write-Output "WMI volume instance not found."
    }

    Write-Output "===================================="
    Write-Output "6. RECOVERY FILE VALIDATION"
    Write-Output "===================================="

    if (Test-Path $KeyFile) {
        Write-Output "Recovery File: PRESENT"
        Write-Output "File Path: $KeyFile"
    }
    else {
        Write-Output "Recovery File: NOT FOUND"
    }

    Write-Output "===================================="
    Write-Output "7. VALIDATION SUMMARY"
    Write-Output "===================================="

    $PolicyValid = (
        $null -ne $Policy -and
        $null -ne $Policy.EncryptionMethodWithXtsOs -and
        [int]$Policy.EncryptionMethodWithXtsOs -eq 7
    )

    $TpmValid = (
        $Tpm.TpmPresent -and
        $Tpm.TpmReady -and
        $Tpm.TpmEnabled -and
        $Tpm.TpmActivated
    )

    $ProtectorsValid = (
        $Recovery.Count -ge 1 -and
        $TpmProtector.Count -ge 1
    )

    Write-Output "TPM Ready             : $TpmValid"
    Write-Output "XTS-AES 256 Policy    : $PolicyValid"
    Write-Output "Required Protectors   : $ProtectorsValid"
    Write-Output "Recovery File Present : $(Test-Path $KeyFile)"

    if ($PolicyValid -and $TpmValid -and $ProtectorsValid) {
        Write-Output "VALIDATION_RESULT=READY"
    }
    else {
        Write-Output "VALIDATION_RESULT=CHECK_REQUIRED"
    }

    Write-Output "READ-ONLY VALIDATION COMPLETED."
}
catch {
    Write-Output "VALIDATION_RESULT=FAILED"
    Write-Output ("ERROR: " + $_.Exception.Message)
    Write-Output ("ERROR TYPE: " + $_.Exception.GetType().FullName)
    exit 1
}
'@

$Result = Invoke-AzVMRunCommand `
    -ResourceGroupName $ResourceGroupName `
    -VMName $VMName `
    -CommandId "RunPowerShellScript" `
    -ScriptString $GuestScript `
    -ErrorAction Stop

$Messages = @($Result.Value | ForEach-Object {
    $_.Message
})

foreach ($Message in $Messages) {
    if ($Message) {
        Write-Output $Message
    }
}

if ($Messages -match "VALIDATION_RESULT=FAILED") {
    throw "Validation script failed. Check output."
}

if ($Messages -match "VALIDATION_RESULT=READY") {
    Write-Output "VM validation completed. Required checks are ready."
}
else {
    Write-Output "VM validation completed. Some settings need review."
}
