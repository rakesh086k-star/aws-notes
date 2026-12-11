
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
    $Drive = "C:"
    $Folder = "C:\Temp"
    $RecoveryFile = Join-Path $Folder "BitLocker-Recovery-$env:COMPUTERNAME.txt"

    # 1. Validate TPM
    $Tpm = Get-Tpm

    if (-not $Tpm.TpmPresent -or -not $Tpm.TpmReady -or -not $Tpm.TpmEnabled) {
        throw "TPM is not ready. Encryption stopped."
    }

    Write-Output "TPM validation successful."

    # 2. Check current volume
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    if ($Volume.VolumeStatus -eq "FullyEncrypted") {
        Write-Output "C: is already fully encrypted."
    }
    else {
        # 3. Create a NEW recovery password and capture it
        Write-Output "Creating a new Recovery Password protector..."

        $PreviousIds = @(
            $Volume.KeyProtector |
            Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
            ForEach-Object { $_.KeyProtectorId }
        )

        $AddedVolume = Add-BitLockerKeyProtector `
            -MountPoint $Drive `
            -RecoveryPasswordProtector `
            -ErrorAction Stop

        $NewRecovery = $AddedVolume.KeyProtector |
            Where-Object {
                $_.KeyProtectorType -eq "RecoveryPassword" -and
                $_.KeyProtectorId -notin $PreviousIds
            } |
            Select-Object -First 1

        if (-not $NewRecovery -or
            [string]::IsNullOrWhiteSpace($NewRecovery.RecoveryPassword) -or
            $NewRecovery.RecoveryPassword.Length -ne 48) {
            throw "New Recovery Password was not returned by Add-BitLockerKeyProtector."
        }

        $RecoveryPassword = $NewRecovery.RecoveryPassword

        # 4. Ensure TPM protector exists
        $Volume = Get-BitLockerVolume -MountPoint $Drive

        $TpmProtector = $Volume.KeyProtector |
            Where-Object { $_.KeyProtectorType -eq "Tpm" } |
            Select-Object -First 1

        if (-not $TpmProtector) {
            Add-BitLockerKeyProtector `
                -MountPoint $Drive `
                -TpmProtector `
                -ErrorAction Stop | Out-Null
        }

        # 5. Save Recovery Password locally
        New-Item -Path $Folder -ItemType Directory -Force | Out-Null

        $Content = @"
Computer Name: $env:COMPUTERNAME
Drive: C:
Recovery Password: $RecoveryPassword
Protector ID: $($NewRecovery.KeyProtectorId)
Created: $(Get-Date)
"@

        Set-Content -Path $RecoveryFile -Value $Content -Force -ErrorAction Stop

        icacls.exe $RecoveryFile /inheritance:r `
            /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

        if ($LASTEXITCODE -ne 0) {
            throw "Could not secure the Recovery File permissions."
        }

        if (-not (Test-Path $RecoveryFile) -or
            (Get-Item $RecoveryFile).Length -eq 0) {
            throw "Recovery File could not be verified."
        }

        Write-Output "Recovery Password saved and verified in C:\Temp."

        # 6. Start FULL volume encryption
        $Volume = Get-BitLockerVolume -MountPoint $Drive

        if ($Volume.VolumeStatus -eq "FullyDecrypted") {
            Write-Output "Starting full C: drive encryption..."

            $BdeOutput = & "$env:SystemRoot\System32\manage-bde.exe" `
                -on C: -em XtsAes256 2>&1

            if ($LASTEXITCODE -ne 0) {
                throw "manage-bde failed. Exit code: $LASTEXITCODE. Details: $BdeOutput"
            }
        }
        elseif ($Volume.VolumeStatus -eq "EncryptionInProgress") {
            Write-Output "Encryption is already in progress."
        }
    }

    # 7. Report status without exposing the Recovery Password
    $FinalVolume = Get-BitLockerVolume -MountPoint $Drive

    Write-Output "----- BITLOCKER STATUS -----"
    Write-Output "Computer: $env:COMPUTERNAME"
    Write-Output "Volume Status: $($FinalVolume.VolumeStatus)"
    Write-Output "Encryption Percentage: $($FinalVolume.EncryptionPercentage)"
    Write-Output "Encryption Method: $($FinalVolume.EncryptionMethod)"
    Write-Output "Protection Status: $($FinalVolume.ProtectionStatus)"
    Write-Output "Recovery File: $RecoveryFile"

    if ($FinalVolume.VolumeStatus -eq "FullyEncrypted" -and
        $FinalVolume.ProtectionStatus -eq "On") {
        Write-Output "SUCCESS: C: is fully encrypted and protection is ON."
    }
    else {
        Write-Output "ENCRYPTION STARTED/IN PROGRESS. Verify again after completion."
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

    Write-Output "Guest Run Command returned."
}
catch {
    Write-Error "RUNBOOK_ERROR: $($_.Exception.Message)"
    throw
}
