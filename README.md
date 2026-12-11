
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

try {
    Write-Output "Connecting to Azure Managed Identity..."

    Connect-AzAccount -Identity -ErrorAction Stop | Out-Null

    $vm = Get-AzVM -ResourceGroupName $ResourceGroupName `
                    -Name $VMName `
                    -ErrorAction Stop

    Write-Output "Target VM verified: $($vm.Name)"
    Write-Output "Preparing BitLocker guest script..."

    $guestScript = @'
$ErrorActionPreference = "Stop"

try {
    Import-Module BitLocker -ErrorAction Stop

    $drive = "C:"
    $keyFolder = "C:\Temp"
    $keyFile = Join-Path $keyFolder ("BitLocker-Recovery-" + $env:COMPUTERNAME + ".txt")
    $manageBde = Join-Path $env:SystemRoot "System32\manage-bde.exe"

    Write-Output "Checking TPM status..."

    $tpm = Get-Tpm -ErrorAction Stop

    if (-not $tpm.TpmPresent -or -not $tpm.TpmReady) {
        throw "TPM is not present or not ready. Encryption stopped."
    }

    Write-Output "TPM validation successful."

    if (-not (Test-Path $keyFolder)) {
        New-Item -Path $keyFolder -ItemType Directory -Force | Out-Null
    }

    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    # Check whether a previously saved recovery key file is valid
    $savedKeyIsValid = $false
    $recoveryPassword = $null
    $recoveryProtectorId = $null

    if (Test-Path $keyFile) {
        try {
            $savedData = Get-Content -Path $keyFile -Raw -ErrorAction Stop |
                         ConvertFrom-Json -ErrorAction Stop

            $candidatePassword = [string]$savedData.RecoveryPassword
            $candidateId = ([string]$savedData.RecoveryProtectorId).Trim("{}")

            $matchingProtector = @(
                $volume.KeyProtector | Where-Object {
                    $_.KeyProtectorType -eq "RecoveryPassword" -and
                    ([string]$_.KeyProtectorId).Trim("{}") -eq $candidateId
                }
            )

            if (
                $candidatePassword -match '^\d{48}$' -and
                $candidateId -and
                $matchingProtector.Count -gt 0
            ) {
                $recoveryPassword = $candidatePassword
                $recoveryProtectorId = $candidateId
                $savedKeyIsValid = $true
            }
        }
        catch {
            $savedKeyIsValid = $false
        }
    }

    # If no valid saved key exists, create one new recovery protector
    if (-not $savedKeyIsValid) {
        Write-Output "Creating a new Recovery Password protector..."

        $addedVolume = Add-BitLockerKeyProtector `
            -MountPoint $drive `
            -RecoveryPasswordProtector `
            -ErrorAction Stop

        $newRecovery = @(
            $addedVolume.KeyProtector | Where-Object {
                $_.KeyProtectorType -eq "RecoveryPassword" -and
                $_.RecoveryPassword
            }
        ) | Select-Object -Last 1

        if (-not $newRecovery) {
            throw "BitLocker did not return the newly generated Recovery Password. Encryption stopped."
        }

        $recoveryPassword = [string]$newRecovery.RecoveryPassword
        $recoveryProtectorId = ([string]$newRecovery.KeyProtectorId).Trim("{}")

        if ($recoveryPassword -notmatch '^\d{48}$') {
            throw "New Recovery Password validation failed. Encryption stopped."
        }

        if (-not $recoveryProtectorId) {
            throw "Recovery Protector ID was not returned. Encryption stopped."
        }

        # Save key locally. Never print the password to job output.
        $keyData = [PSCustomObject]@{
            ComputerName       = $env:COMPUTERNAME
            RecoveryProtectorId = $recoveryProtectorId
            RecoveryPassword   = $recoveryPassword
            CreatedOn          = (Get-Date).ToString("yyyy-MM-dd HH:mm:ss")
        }

        $keyData | ConvertTo-Json |
            Set-Content -Path $keyFile -Encoding ASCII -Force -ErrorAction Stop

        # Restrict file access to SYSTEM and local Administrators
        & icacls.exe $keyFile /inheritance:r `
            /grant:r '*S-1-5-18:(F)' '*S-1-5-32-544:(F)' | Out-Null

        if ($LASTEXITCODE -ne 0) {
            throw "Could not secure Recovery Password file permissions. Encryption stopped."
        }

        # Verify saved file
        $verifyData = Get-Content -Path $keyFile -Raw -ErrorAction Stop |
                      ConvertFrom-Json -ErrorAction Stop

        if (
            [string]$verifyData.RecoveryPassword -ne $recoveryPassword -or
            ([string]$verifyData.RecoveryProtectorId).Trim("{}") -ne $recoveryProtectorId
        ) {
            throw "Recovery Password file verification failed. Encryption stopped."
        }

        Write-Output "New Recovery Password saved and verified securely."
    }
    else {
        Write-Output "Previously saved Recovery Password file verified."
    }

    # Refresh volume information
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    # Confirm saved recovery protector still exists
    $recoveryExists = @(
        $volume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword" -and
            ([string]$_.KeyProtectorId).Trim("{}") -eq $recoveryProtectorId
        }
    ).Count -gt 0

    if (-not $recoveryExists) {
        throw "Saved Recovery Password protector is not present on C:. Encryption stopped."
    }

    # Ensure TPM protector exists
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

    # Refresh and verify both protectors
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
        throw "TPM or Recovery Password protector verification failed. Encryption stopped."
    }

    Write-Output "TPM protector verified."
    Write-Output "Recovery Password protector verified."
    Write-Output "Recovery key file verified."
    
    # Start or resume encryption
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    switch ([string]$volume.VolumeStatus) {

        "FullyDecrypted" {
            Write-Output "Starting full C: drive encryption using XTS-AES 256..."

            # Do not add -usedspaceonly. This requests full-volume encryption.
            # XTS-AES 256 spelling is based on the accepted values shown on your VM.
            $bdeOutput = & $manageBde -on $drive -em xts_aes256 -skiphardwaretest 2>&1
            $bdeExitCode = $LASTEXITCODE

            if ($bdeExitCode -ne 0) {
                throw "manage-bde encryption command failed. Exit code: $bdeExitCode. Output: $($bdeOutput -join ' ')"
            }

            Write-Output "Full-drive encryption command submitted successfully."
        }

        "EncryptionPaused" {
            Write-Output "Encryption is paused. Resuming..."
            Resume-BitLocker -MountPoint $drive -ErrorAction Stop | Out-Null
        }

        "EncryptionInProgress" {
            Write-Output "Encryption is already in progress. No new encryption started."
        }

        "FullyEncrypted" {
            Write-Output "C: drive is already fully encrypted."
        }

        default {
            throw "Unexpected BitLocker volume status: $($volume.VolumeStatus)"
        }
    }

    # Final status
    $finalVolume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    Write-Output "----------------------------------------"
    Write-Output "BITLOCKER RUNBOOK RESULT"
    Write-Output "Computer: $env:COMPUTERNAME"
    Write-Output "Volume: $drive"
    Write-Output "Volume Status: $($finalVolume.VolumeStatus)"
    Write-Output "Encryption Method: $($finalVolume.EncryptionMethod)"
    Write-Output "Encryption Percentage: $($finalVolume.EncryptionPercentage)"
    Write-Output "Recovery key file: $keyFile"
    Write-Output "Recovery Password: Not displayed"
    Write-Output "----------------------------------------"
}
catch {
    Write-Output "GUEST_ERROR: $($_.Exception.Message)"
    throw
}
'@

    # Save guest script in the Automation worker's temporary folder
    $scriptPath = Join-Path $env:TEMP ("AVD-BitLocker-" + [guid]::NewGuid().ToString() + ".ps1")

    Set-Content -Path $scriptPath -Value $guestScript -Encoding UTF8 -Force

    Write-Output "Executing BitLocker script inside VM..."

    $runResult = Invoke-AzVMRunCommand `
        -ResourceGroupName $ResourceGroupName `
        -VMName $VMName `
        -CommandId "RunPowerShellScript" `
        -ScriptPath $scriptPath `
        -ErrorAction Stop

    $messages = @(
        $runResult.Value | ForEach-Object { $_.Message }
    )

    foreach ($message in $messages) {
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
