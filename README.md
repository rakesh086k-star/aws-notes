
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

try {
    # Connect to Azure using Automation Account Managed Identity
    Connect-AzAccount -Identity | Out-Null

    Write-Output "Starting BitLocker configuration for VM: $VMName"

    # Script executed inside the target Windows VM
    $GuestScript = @'
$ErrorActionPreference = "Stop"

try {
    $Drive = "C:"
    $KeyFolder = "C:\Temp"
    $KeyFile = Join-Path $KeyFolder "BitLocker-Recovery-$env:COMPUTERNAME.txt"

    # Validate TPM
    $Tpm = Get-Tpm
    if (-not $Tpm.TpmPresent -or -not $Tpm.TpmReady) {
        throw "TPM is not present or not ready. BitLocker was not started."
    }

    # Read current BitLocker state
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    # Ensure a Recovery Password protector exists
    $RecoveryProtector = $Volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    if (-not $RecoveryProtector) {
        Add-BitLockerKeyProtector -MountPoint $Drive -RecoveryPasswordProtector | Out-Null
        $Volume = Get-BitLockerVolume -MountPoint $Drive

        $RecoveryProtector = $Volume.KeyProtector |
            Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
            Select-Object -First 1
    }

    if (-not $RecoveryProtector -or -not $RecoveryProtector.RecoveryPassword) {
        throw "Recovery Password protector could not be created or retrieved."
    }

    # Create recovery-key file and secure its permissions
    New-Item -Path $KeyFolder -ItemType Directory -Force | Out-Null

    $KeyContent = @"
Computer Name: $env:COMPUTERNAME
Drive: $Drive
Recovery Password: $($RecoveryProtector.RecoveryPassword)
Protector ID: $($RecoveryProtector.KeyProtectorId)
Generated: $(Get-Date -Format "yyyy-MM-dd HH:mm:ss")
"@

    Set-Content -Path $KeyFile -Value $KeyContent -Encoding ASCII -Force

    # Restrict file access to SYSTEM and local Administrators
    & icacls.exe $KeyFile /inheritance:r /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0 -or -not (Test-Path $KeyFile) -or (Get-Item $KeyFile).Length -eq 0) {
        throw "Recovery-key file could not be secured or verified."
    }

    $Volume = Get-BitLockerVolume -MountPoint $Drive

    # Start full-volume encryption only when the drive is fully decrypted
    if ($Volume.VolumeStatus -eq "FullyDecrypted") {

        # If a TPM protector already exists, remove it before creating
        # the TPM protector through Enable-BitLocker.
        $ExistingTpm = $Volume.KeyProtector |
            Where-Object { $_.KeyProtectorType -eq "Tpm" }

        foreach ($Protector in $ExistingTpm) {
            Remove-BitLockerKeyProtector -MountPoint $Drive `
                -KeyProtectorId $Protector.KeyProtectorId | Out-Null
        }

        # Full encryption: UsedSpaceOnly is intentionally NOT specified.
        Enable-BitLocker -MountPoint $Drive `
            -EncryptionMethod XtsAes256 `
            -TpmProtector `
            -SkipHardwareTest | Out-Null
    }
    elseif ($Volume.VolumeStatus -eq "EncryptionInProgress") {
        Write-Output "Encryption is already in progress. No new encryption command was issued."
    }
    elseif ($Volume.VolumeStatus -eq "FullyEncrypted") {
        if ($Volume.ProtectionStatus -eq "Off") {
            Resume-BitLocker -MountPoint $Drive
        }
        Write-Output "Drive is already fully encrypted."
    }
    else {
        throw "Unexpected BitLocker state: $($Volume.VolumeStatus)"
    }

    # Return status only. Never return the recovery password in job output.
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    [PSCustomObject]@{
        Status              = "Success"
        ComputerName        = $env:COMPUTERNAME
        Drive               = $Drive
        VolumeStatus        = $Volume.VolumeStatus
        EncryptionMethod    = $Volume.EncryptionMethod
        EncryptionPercentage= $Volume.EncryptionPercentage
        ProtectionStatus    = $Volume.ProtectionStatus
        RecoveryKeyFile     = $KeyFile
        Message             = "BitLocker configuration completed or encryption is continuing."
    } | ConvertTo-Json -Compress
}
catch {
    [PSCustomObject]@{
        Status       = "Failed"
        ComputerName = $env:COMPUTERNAME
        Error        = $_.Exception.Message
    } | ConvertTo-Json -Compress

    exit 1
}
'@

    # Execute inside the selected Azure VM
    $Result = Invoke-AzVMRunCommand `
        -ResourceGroupName $ResourceGroupName `
        -VMName $VMName `
        -CommandId "RunPowerShellScript" `
        -ScriptString $GuestScript `
        -ErrorAction Stop

    foreach ($Entry in $Result.Value) {
        if ($Entry.Message) {
            Write-Output $Entry.Message
        }
    }

    Write-Output "Guest command submitted successfully for VM: $VMName"
}
catch {
    Write-Error "Runbook failed: $($_.Exception.Message)"
    throw
}
