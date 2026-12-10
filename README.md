Get-Tpm | Select-Object TpmPresent,TpmReady,TpmEnabled,TpmActivated


Get-BitLockerVolume -MountPoint C: |
Select-Object MountPoint,VolumeStatus,ProtectionStatus,EncryptionMethod


(Get-BitLockerVolume -MountPoint C:).KeyProtector |
Select-Object KeyProtectorType,KeyProtectorId