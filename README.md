
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

try {
    Write-Output "Connecting to Azure using Managed Identity..."

    Connect-AzAccount -Identity -ErrorAction Stop | Out-Null

    Write-Output "Connected to Azure."
    Write-Output "Target VM: $VMName"
    Write-Output "Resource Group: $ResourceGroupName"

    $GuestScript = @'
$ErrorActionPreference = "Stop"

try {
    $MountPoint = "C:"
    $RecoveryFolder = "C:\Temp"
    $RecoveryFile = Join-Path $RecoveryFolder "BitLocker-Recovery-$env:COMPUTERNAME.txt"

    Write-Output "Checking TPM..."

    $Tpm = Get-Tpm

    if (-not $Tpm.TpmPresent -or -not $Tpm.TpmReady -or -not $Tpm.TpmEnabled) {
        throw "TPM is not present, ready and enabled. BitLocker operation stopped."
    }

    Write-Output "TPM validation successful."

    $Volume = Get-BitLockerVolume -MountPoint $MountPoint

    if ($Volume.VolumeStatus -eq "FullyDecrypted") {

        Write-Output "C: is fully decrypted. Preparing protectors..."

        $Volume = Get-BitLockerVolume -MountPoint $MountPoint

        $RecoveryProtector = $Volume.KeyProtector |
            Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
            Select-Object -First 1

        if (-not $RecoveryProtector) {
            Add-BitLockerKeyProtector -MountPoint $MountPoint `
                -RecoveryPasswordProtector | Out-Null
        }

        $Volume = Get-BitLockerVolume -MountPoint $MountPoint

        $TpmProtector = $Volume.KeyProtector |
            Where-Object { $_.KeyProtectorType -eq "Tpm" } |
            Select-Object -First 1

        if (-not $TpmProtector) {
            Add-BitLockerKeyProtector -MountPoint $MountPoint `
                -TpmProtector | Out-Null
        }
    }

    $Volume = Get-BitLockerVolume -MountPoint $MountPoint

    $RecoveryProtector = $Volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    $TpmProtector = $Volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "Tpm" } |
        Select-Object -First 1

    if (-not $RecoveryProtector) {
        throw "Recovery Password protector is missing."
    }

    if (-not $TpmProtector) {
        throw "TPM protector is missing."
    }

    $RecoveryPassword = $RecoveryProtector.RecoveryPassword

    if ([string]::IsNullOrWhiteSpace($RecoveryPassword) -or
        $RecoveryPassword.Length -ne 48) {
        throw "A valid 48-digit Recovery Password could not be retrieved."
    }

    New-Item -Path $RecoveryFolder -ItemType Directory -Force |
        Out-Null

    $RecoveryContent = @"
Computer Name: $env:COMPUTERNAME
Drive: C:
Recovery Password: $RecoveryPassword
Protector ID: $($RecoveryProtector.KeyProtectorId)
Created: $(Get-Date)
"@

    Set-Content -Path $RecoveryFile -Value $RecoveryContent -Force

    icacls.exe $RecoveryFile /inheritance:r `
        /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Could not restrict Recovery File permissions."
    }

    if (-not (Test-Path $RecoveryFile) -or
        (Get-Item $RecoveryFile).Length -eq 0) {
        throw "Recovery File creation could not be verified."
    }

    Write-Output "Recovery File saved and verified in C:\Temp."

    $Volume = Get-BitLockerVolume -MountPoint $MountPoint

    if ($Volume.VolumeStatus -eq "FullyDecrypted") {

        Write-Output "Starting FULL drive encryption..."

        & manage-bde.exe -on C: -em XtsAes256

        if ($LASTEXITCODE -ne 0) {
            throw "manage-bde failed to start encryption. Exit code: $LASTEXITCODE"
        }
    }
    elseif ($Volume.VolumeStatus -eq "EncryptionInProgress") {
        Write-Output "Encryption is already in progress. No duplicate operation started."
    }
    elseif ($Volume.VolumeStatus -eq "FullyEncrypted") {
        Write-Output "C: is already fully encrypted."
    }
    else {
        throw "Unexpected BitLocker Volume Status: $($Volume.VolumeStatus)"
    }

    $FinalVolume = Get-BitLockerVolume -MountPoint $MountPoint

    Write-Output "----- BITLOCKER STATUS -----"
    Write-Output "Computer: $env:COMPUTERNAME"
    Write-Output "Volume Status: $($FinalVolume.VolumeStatus)"
    Write-Output "Encryption Percentage: $($FinalVolume.EncryptionPercentage)"
    Write-Output "Encryption Method: $($FinalVolume.EncryptionMethod)"
    Write-Output "Protection Status: $($FinalVolume.ProtectionStatus)"
    Write-Output "Recovery File: $RecoveryFile"
    Write-Output "TPM Protector: Present"
    Write-Output "Recovery Password Protector: Present"

    if ($FinalVolume.VolumeStatus -eq "FullyEncrypted" -and
        $FinalVolume.ProtectionStatus -eq "On") {
        Write-Output "SUCCESS: C: is FULLY ENCRYPTED and protection is ON."
    }
    else {
        Write-Output "ENCRYPTION STARTED OR IN PROGRESS. Check status again after completion."
    }
}
catch {
    Write-Output "GUEST_ERROR: $($_.Exception.Message)"
    throw
}
'@

    Write-Output "Starting BitLocker operation inside guest VM..."

    $Result = Invoke-AzVMRunCommand `
        -ResourceGroupName $ResourceGroupName `
        -VMName $VMName `
        -CommandId "RunPowerShellScript" `
        -ScriptString $GuestScript `
        -ErrorAction Stop

    foreach ($Item in $Result.Value) {
        Write-Output $Item.Message
    }

    Write-Output "Guest Run Command completed."
}
catch {
    Write-Error "RUNBOOK_ERROR: $($_.Exception.Message)"
    throw
}
