Write-Output "=== OS INFORMATION ==="
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber

Write-Output "=== TPM STATUS ==="
Get-Tpm | Format-List TpmPresent,TpmReady,TpmEnabled,TpmActivated

Write-Output "=== BITLOCKER VOLUME ==="
Get-BitLockerVolume -MountPoint C: | Format-List *

Write-Output "=== BITLOCKER POLICY ==="
reg query "HKLM\SOFTWARE\Policies\Microsoft\FVE" /s

Write-Output "=== MANAGE-BDE STATUS ==="
C:\Windows\System32\manage-bde.exe -status C: