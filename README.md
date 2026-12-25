
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

Connect-AzAccount -Identity | Out-Null

$Script = @'
Write-Output "===== TPM STATUS ====="
Get-Tpm | Format-List TpmPresent,TpmReady,TpmEnabled,TpmActivated

Write-Output "===== BITLOCKER VOLUME ====="
Get-BitLockerVolume -MountPoint C: |
    Format-List MountPoint,VolumeStatus,EncryptionMethod,EncryptionPercentage,ProtectionStatus,LockStatus

Write-Output "===== KEY PROTECTORS ====="
Get-BitLockerVolume -MountPoint C: |
    Select-Object -ExpandProperty KeyProtector |
    Select-Object KeyProtectorType,KeyProtectorId |
    Format-Table -AutoSize

Write-Output "===== ENCRYPTION POLICY ====="
$P = "HKLM:\SOFTWARE\Policies\Microsoft\FVE"

if (Test-Path $P) {
    Get-ItemProperty $P |
        Select-Object EncryptionMethod,EncryptionMethodWithXtsOs,
        OSRequireActiveDirectoryBackup,OSActiveDirectoryBackup |
        Format-List
}
else {
    Write-Output "No FVE policy key found."
}

Write-Output "===== WMI ENCRYPTION METHOD ====="
$V = Get-CimInstance `
    -Namespace root\CIMV2\Security\MicrosoftVolumeEncryption `
    -ClassName Win32_EncryptableVolume `
    -Filter "DriveLetter='C:'"

Invoke-CimMethod -InputObject $V -MethodName GetEncryptionMethod |
    Format-List *
'@

$Result = Invoke-AzVMRunCommand `
    -ResourceGroupName $ResourceGroupName `
    -VMName $VMName `
    -CommandId RunPowerShellScript `
    -ScriptString $Script `
    -ErrorAction Stop

$Result.Value | ForEach-Object {
    Write-Output $_.Message
}
