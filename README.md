
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

try {
    Import-Module Az.Accounts -ErrorAction Stop
    Import-Module Az.Compute -ErrorAction Stop

    Write-Output "Connecting to Azure Managed Identity..."

    Connect-AzAccount -Identity -ErrorAction Stop | Out-Null

    $vm = Get-AzVM -ResourceGroupName $ResourceGroupName `
                   -Name $VMName `
                   -ErrorAction Stop

    Write-Output "Target VM verified: $($vm.Name)"
    Write-Output "Executing BitLocker script inside VM..."

    $guestScript = @'
$ErrorActionPreference = "Stop"

try {
    Import-Module BitLocker -ErrorAction Stop

    $mountPoint = "C:"
    $tempFolder = "C:\Temp"
    $keyFile = Join-Path $tempFolder ("BitLocker-Recovery-" + $env:COMPUTERNAME + ".json")

    # 1. Validate TPM
    $tpm = Get-Tpm -ErrorAction Stop

    if (-not $tpm.TpmPresent -or -not $tpm.TpmReady) {
        throw "TPM is not present or ready."
    }

    Write-Output "TPM validation successful."

    # 2. Get current BitLocker status
    $volume = Get-BitLockerVolume -MountPoint $mountPoint -ErrorAction Stop

    # 3. Verify Recovery Password protector
    $recoveryProtectors = @(
        $volume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword"
        }
    )

    if ($recoveryProtectors.Count -eq 0) {
        throw "Recovery Password protector is missing. Encryption stopped."
    }

    if ($recoveryProtectors.Count -ne 1) {
        throw "Multiple Recovery Password protectors found. Manual verification required."
    }

    # 4. Verify existing recovery key file
    if (-not (Test-Path $keyFile)) {
        throw "Recovery key file is missing. Encryption stopped."
    }

    $savedData = Get-Content -Path $keyFile -Raw |
                 ConvertFrom-Json -ErrorAction Stop

    $savedPassword = ([string]$savedData.RecoveryPassword) -replace '\D', ''
    $savedProtectorId = ([string]$savedData.RecoveryProtectorId).Trim("{}")

    if ($savedPassword -notmatch '^\d{48}$') {
        throw "Saved Recovery Password is invalid."
    }

    $matchingProtector = @(
        $recoveryProtectors | Where-Object {
            ([string]$_.KeyProtectorId).Trim("{}") -eq $savedProtectorId
        }
    )

    if ($matchingProtector.Count -eq 0) {
        throw "Saved Recovery Password does not match the existing protector."
    }

    Write-Output "Existing recovery key file verified."
    Write-Output "Recovery Password protector verified."

    # 5. Check TPM protector
    $tpmProtectors = @(
        $volume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "Tpm"
        }
    )

    if ($tpmProtectors.Count -gt 1) {
        throw "Multiple TPM protectors found. Manual verification required."
    }

    Write-Output "TPM protector check completed."

    # 6. Start full-drive encryption
    switch ([string]$volume.VolumeStatus) {

        "FullyDecrypted" {

            Write-Output "Preparing full C: drive encryption..."

            # Keep the Recovery Password protector.
            # Replace existing TPM protector only after verifying recovery key.
            foreach ($protector in $tpmProtectors) {
                Remove-BitLockerKeyProtector `
                    -MountPoint $mountPoint `
                    -KeyProtectorId $protector.KeyProtectorId `
                    -ErrorAction Stop | Out-Null
            }

            # Full-volume encryption:
            # UsedSpaceOnly is intentionally omitted.
            Enable-BitLocker `
                -MountPoint $mountPoint `
                -EncryptionMethod XtsAes256 `
                -TpmProtector `
                -SkipHardwareTest `
                -ErrorAction Stop | Out-Null

            Write-Output "Full C: drive encryption command submitted."
        }

        "EncryptionInProgress" {
            Write-Output "Encryption is already in progress. No new encryption started."
        }

        "EncryptionPaused" {
            Resume-BitLocker -MountPoint $mountPoint -ErrorAction Stop | Out-Null
            Write-Output "Existing encryption resumed."
        }

        "FullyEncrypted" {
            Write-Output "C: drive is already fully encrypted."
        }

        default {
            throw "Unexpected BitLocker volume status: $($volume.VolumeStatus)"
        }
    }

    # 7. Verify final status
    $finalVolume = Get-BitLockerVolume -MountPoint $mountPoint -ErrorAction Stop

    $finalTpm = @(
        $finalVolume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "Tpm"
        }
    )

    $finalRecovery = @(
        $finalVolume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword" -and
            ([string]$_.KeyProtectorId).Trim("{}") -eq $savedProtectorId
        }
    )

    if ($finalTpm.Count -eq 0 -or $finalRecovery.Count -eq 0) {
        throw "Final TPM or Recovery Password protector verification failed."
    }

    [PSCustomObject]@{
        Status               = "Success"
        ComputerName         = $env:COMPUTERNAME
        VolumeStatus         = [string]$finalVolume.VolumeStatus
        ProtectionStatus     = [string]$finalVolume.ProtectionStatus
        EncryptionMethod     = [string]$finalVolume.EncryptionMethod
        EncryptionPercentage = $finalVolume.EncryptionPercentage
        TPMProtector          = "Verified"
        RecoveryProtector     = "Verified"
        RecoveryFile          = $keyFile
        Message               = "Full-volume encryption request processed."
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

    $result = Invoke-AzVMRunCommand `
        -ResourceGroupName $ResourceGroupName `
        -VMName $VMName `
        -CommandId "RunPowerShellScript" `
        -ScriptString $guestScript `
        -ErrorAction Stop

    foreach ($entry in $result.Value) {
        if ($entry.Message) {
            Write-Output $entry.Message

            if ($entry.Message -match '"Status"\s*:\s*"Failed"') {
                throw "Guest VM reported a BitLocker failure."
            }
        }
    }

    Write-Output "Runbook execution completed."
}
catch {
    Write-Error ("RUNBOOK FAILED: " + $_.Exception.Message)
    throw
}
