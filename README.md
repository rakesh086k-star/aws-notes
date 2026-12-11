
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"
$scriptPath = $null

try {
    Write-Output "Connecting to Azure Managed Identity..."
    Connect-AzAccount -Identity -ErrorAction Stop | Out-Null

    $vm = Get-AzVM -ResourceGroupName $ResourceGroupName -Name $VMName -ErrorAction Stop
    Write-Output "Target VM verified: $($vm.Name)"

    $guestScript = @'
$ErrorActionPreference = "Stop"

try {
    Import-Module BitLocker -ErrorAction Stop

    $drive = "C:"
    $keyFolder = "C:\Temp"
    $keyFile = Join-Path $keyFolder ("BitLocker-Recovery-" + $env:COMPUTERNAME + ".json")
    $manageBde = Join-Path $env:SystemRoot "System32\manage-bde.exe"

    Write-Output "Checking TPM..."
    $tpm = Get-Tpm -ErrorAction Stop

    if (-not $tpm.TpmPresent -or -not $tpm.TpmReady) {
        throw "TPM is not present or ready. Encryption stopped."
    }

    Write-Output "TPM validation successful."

    if (-not (Test-Path $keyFolder)) {
        New-Item -Path $keyFolder -ItemType Directory -Force | Out-Null
    }

    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    $recoveryPassword = $null
    $recoveryProtectorId = $null
    $keyFileValid = $false

    # Reuse a previously saved key only if its protector ID still exists.
    if (Test-Path $keyFile) {
        try {
            $saved = Get-Content -Path $keyFile -Raw -ErrorAction Stop |
                     ConvertFrom-Json -ErrorAction Stop

            $savedPassword = ([string]$saved.RecoveryPassword) -replace '\D', ''
            $savedId = ([string]$saved.RecoveryProtectorId).Trim("{}")

            $savedProtector = @(
                $volume.KeyProtector | Where-Object {
                    $_.KeyProtectorType -eq "RecoveryPassword" -and
                    ([string]$_.KeyProtectorId).Trim("{}") -eq $savedId
                }
            )

            if ($savedPassword -match '^\d{48}$' -and $savedProtector.Count -gt 0) {
                $recoveryPassword = $savedPassword
                $recoveryProtectorId = $savedId
                $keyFileValid = $true
            }
        }
        catch {
            $keyFileValid = $false
        }
    }

    # If no valid saved file exists, try to recover the password
    # from an existing Recovery Password protector.
    if (-not $keyFileValid) {
        $existingRecovery = @(
            $volume.KeyProtector | Where-Object {
                $_.KeyProtectorType -eq "RecoveryPassword"
            }
        ) | Select-Object -First 1

        if ($existingRecovery) {
            Write-Output "Existing Recovery Password protector found."

            $recoveryPassword = ([string]$existingRecovery.RecoveryPassword) -replace '\D', ''
            $recoveryProtectorId = ([string]$existingRecovery.KeyProtectorId).Trim("{}")

            if ($recoveryPassword -notmatch '^\d{48}$') {
                throw "Existing Recovery Password is not available in a valid 48-digit format. No new protector was added and encryption was stopped."
            }

            if (-not $recoveryProtectorId) {
                throw "Existing Recovery Protector ID is missing. Encryption stopped."
            }
        }
        else {
            Write-Output "No Recovery Password protector found. Creating one..."

            # Suppress the cmdlet warning because it can contain the recovery password.
            $addedVolume = Add-BitLockerKeyProtector `
                -MountPoint $drive `
                -RecoveryPasswordProtector `
                -WarningAction SilentlyContinue `
                -ErrorAction Stop 3>$null

            $newRecovery = @(
                $addedVolume.KeyProtector | Where-Object {
                    $_.KeyProtectorType -eq "RecoveryPassword"
                }
            ) | Select-Object -Last 1

            if (-not $newRecovery) {
                throw "BitLocker did not return the new Recovery Password protector. Encryption stopped."
            }

            # Normalize hyphens, spaces and other separators before validation.
            $recoveryPassword = ([string]$newRecovery.RecoveryPassword) -replace '\D', ''
            $recoveryProtectorId = ([string]$newRecovery.KeyProtectorId).Trim("{}")

            if ($recoveryPassword -notmatch '^\d{48}$') {
                throw "New Recovery Password validation failed. Encryption stopped."
            }

            if (-not $recoveryProtectorId) {
                throw "New Recovery Protector ID is missing. Encryption stopped."
            }
        }

        # Save the key and protector ID. Never print the password.
        $keyData = [PSCustomObject]@{
            ComputerName        = $env:COMPUTERNAME
            RecoveryProtectorId = $recoveryProtectorId
            RecoveryPassword    = $recoveryPassword
            CreatedOn           = (Get-Date).ToString("yyyy-MM-dd HH:mm:ss")
        }

        $keyData | ConvertTo-Json |
            Set-Content -Path $keyFile -Encoding ASCII -Force -ErrorAction Stop

        # Restrict access to SYSTEM and local Administrators.
        & icacls.exe $keyFile /inheritance:r `
            /grant:r '*S-1-5-18:(F)' '*S-1-5-32-544:(F)' | Out-Null

        if ($LASTEXITCODE -ne 0) {
            throw "Could not secure recovery file permissions. Encryption stopped."
        }

        # Verify saved key and protector ID.
        $verify = Get-Content -Path $keyFile -Raw -ErrorAction Stop |
                  ConvertFrom-Json -ErrorAction Stop

        $verifyPassword = ([string]$verify.RecoveryPassword) -replace '\D', ''
        $verifyId = ([string]$verify.RecoveryProtectorId).Trim("{}")

        if (
            $verifyPassword -ne $recoveryPassword -or
            $verifyId -ne $recoveryProtectorId
        ) {
            throw "Recovery file verification failed. Encryption stopped."
        }

        Write-Output "Recovery Password file saved and verified."
    }
    else {
        Write-Output "Existing recovery key file verified."
    }

    # Refresh volume and verify the selected Recovery Password protector.
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    $recoveryExists = @(
        $volume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword" -and
            ([string]$_.KeyProtectorId).Trim("{}") -eq $recoveryProtectorId
        }
    ).Count -gt 0

    if (-not $recoveryExists) {
        throw "Recovery Password protector verification failed. Encryption stopped."
    }

    # Ensure TPM protector exists.
    $tpmExists = @(
        $volume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "Tpm"
        }
    ).Count -gt 0

    if (-not $tpmExists) {
        Write-Output "Adding TPM protector..."
        $null = Add-BitLockerKeyProtector `
            -MountPoint $drive `
            -TpmProtector `
            -ErrorAction Stop
    }

    # Verify both protectors again.
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    $tpmExists = @(
        $volume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "Tpm"
        }
    ).Count -gt 0

    $recoveryExists = @(
        $volume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword" -and
            ([string]$_.KeyProtectorId).Trim("{}") -eq $recoveryProtectorId
        }
    ).Count -gt 0

    if (-not $tpmExists -or -not $recoveryExists) {
        throw "Required TPM or Recovery Password protector is missing. Encryption stopped."
    }

    Write-Output "TPM protector verified."
    Write-Output "Recovery Password protector verified."

    # Start, resume, or report encryption state.
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    switch ([string]$volume.VolumeStatus) {
        "FullyDecrypted" {
            Write-Output "Starting full C: drive encryption with XTS-AES 256..."

            # No -usedspaceonly: request full-volume encryption.
            # This XTS spelling is based on the accepted values shown on your VM.
            $bdeOutput = & $manageBde -on $drive -em xts_aes256 -skiphardwaretest 2>&1
            $bdeExitCode = $LASTEXITCODE

            if ($bdeExitCode -ne 0) {
                throw "BitLocker encryption command failed. Exit code: $bdeExitCode."
            }

            Write-Output "Full-drive encryption command submitted."
        }

        "EncryptionPaused" {
            Write-Output "Encryption is paused. Resuming..."
            Resume-BitLocker -MountPoint $drive -ErrorAction Stop | Out-Null
        }

        "EncryptionInProgress" {
            Write-Output "Encryption is already in progress. No duplicate operation started."
        }

        "FullyEncrypted" {
            Write-Output "C: drive is already fully encrypted."
        }

        default {
            throw "Unexpected BitLocker volume status: $($volume.VolumeStatus)"
        }
    }

    $finalVolume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    Write-Output "---------- BITLOCKER RESULT ----------"
    Write-Output "Computer: $env:COMPUTERNAME"
    Write-Output "Volume: $drive"
    Write-Output "Volume Status: $($finalVolume.VolumeStatus)"
    Write-Output "Encryption Method: $($finalVolume.EncryptionMethod)"
    Write-Output "Encryption Percentage: $($finalVolume.EncryptionPercentage)"
    Write-Output "Recovery key file: $keyFile"
    Write-Output "Recovery Password: Not displayed"
    Write-Output "--------------------------------------"
}
catch {
    Write-Output "GUEST_ERROR: $($_.Exception.Message)"
    throw
}
'@

    $scriptPath = Join-Path $env:TEMP ("AVD-BitLocker-" + [guid]::NewGuid().ToString() + ".ps1")
    Set-Content -Path $scriptPath -Value $guestScript -Encoding UTF8 -Force

    Write-Output "Executing BitLocker script inside VM..."

    $runResult = Invoke-AzVMRunCommand `
        -ResourceGroupName $ResourceGroupName `
        -VMName $VMName `
        -CommandId "RunPowerShellScript" `
        -ScriptPath $scriptPath `
        -ErrorAction Stop

    foreach ($item in $runResult.Value) {
        $message = [string]$item.Message

        if ($message -match "GUEST_ERROR:") {
            throw "Guest VM reported an error. $message"
        }

        if ($message) {
            Write-Output $message
        }
    }

    Write-Output "RunCommand execution completed."
}
catch {
    Write-Error "RUNBOOK FAILED: $($_.Exception.Message)"
    throw
}
finally {
    if ($scriptPath -and (Test-Path $scriptPath)) {
        Remove-Item -Path $scriptPath -Force -ErrorAction SilentlyContinue
    }
}
