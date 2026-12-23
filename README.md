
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

    # Verify target VM
    $vm = Get-AzVM -ResourceGroupName $ResourceGroupName -Name $VMName -ErrorAction Stop
    Write-Output "Target VM verified: $($vm.Name)"

    # PowerShell script executed inside the guest VM
    $guestScript = @'
$ErrorActionPreference = "Stop"

try {
    Import-Module BitLocker -ErrorAction Stop

    $drive = "C:"
    $keyFolder = "C:\Temp"
    $keyFile = Join-Path $keyFolder ("BitLocker-Recovery-" + $env:COMPUTERNAME + ".json")

    # Check TPM
    $tpm = Get-Tpm -ErrorAction Stop

    if (-not $tpm.TpmPresent -or -not $tpm.TpmReady) {
        throw "TPM is not present or ready. Encryption stopped."
    }

    Write-Output "TPM validation successful."

    if (-not (Test-Path $keyFolder)) {
        New-Item -Path $keyFolder -ItemType Directory -Force | Out-Null
    }

    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    # Check for an existing Recovery Password protector
    $recoveryProtectors = @(
        $volume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword"
        }
    )

    $recoveryPassword = $null
    $recoveryProtectorId = $null

    if ($recoveryProtectors.Count -eq 0) {

        Write-Output "Creating Recovery Password protector..."

        $addedVolume = Add-BitLockerKeyProtector `
            -MountPoint $drive `
            -RecoveryPasswordProtector `
            -WarningAction SilentlyContinue `
            -ErrorAction Stop 3>$null

        $newProtector = @(
            $addedVolume.KeyProtector | Where-Object {
                $_.KeyProtectorType -eq "RecoveryPassword"
            }
        ) | Select-Object -Last 1

        if (-not $newProtector) {
            throw "Recovery Password protector was not returned. Encryption stopped."
        }

        $recoveryPassword = ([string]$newProtector.RecoveryPassword) -replace '\D', ''
        $recoveryProtectorId = ([string]$newProtector.KeyProtectorId).Trim("{}")

        if ($recoveryPassword -notmatch '^\d{48}$') {
            throw "New Recovery Password is not a valid 48-digit value. Encryption stopped."
        }

        if (-not $recoveryProtectorId) {
            throw "Recovery Protector ID is missing. Encryption stopped."
        }

        # Save recovery key locally. Do not print the key.
        $keyData = [PSCustomObject]@{
            ComputerName        = $env:COMPUTERNAME
            RecoveryProtectorId = $recoveryProtectorId
            RecoveryPassword    = $recoveryPassword
            CreatedOn           = (Get-Date).ToString("yyyy-MM-dd HH:mm:ss")
        }

        $keyData | ConvertTo-Json |
            Set-Content -Path $keyFile -Encoding ASCII -Force -ErrorAction Stop

        # Restrict file access to SYSTEM and local Administrators
        & icacls.exe $keyFile /inheritance:r `
            /grant:r '*S-1-5-18:(F)' '*S-1-5-32-544:(F)' | Out-Null

        if ($LASTEXITCODE -ne 0) {
            throw "Could not secure recovery file permissions. Encryption stopped."
        }

        # Verify saved file
        $savedData = Get-Content -Path $keyFile -Raw |
                     ConvertFrom-Json -ErrorAction Stop

        $savedPassword = ([string]$savedData.RecoveryPassword) -replace '\D', ''

        if ($savedPassword -ne $recoveryPassword) {
            throw "Recovery file verification failed. Encryption stopped."
        }

        Write-Output "Recovery Password file saved and verified."
    }
    else {
        Write-Output "Existing Recovery Password protector found."

        # Reuse an existing key file only when its protector ID matches.
        if (-not (Test-Path $keyFile)) {
            throw "A Recovery Password protector already exists, but its verified key file is missing. No new protector was added. Encryption stopped."
        }

        $savedData = Get-Content -Path $keyFile -Raw |
                     ConvertFrom-Json -ErrorAction Stop

        $recoveryPassword = ([string]$savedData.RecoveryPassword) -replace '\D', ''
        $recoveryProtectorId = ([string]$savedData.RecoveryProtectorId).Trim("{}")

        if ($recoveryPassword -notmatch '^\d{48}$') {
            throw "Saved Recovery Password is invalid. Encryption stopped."
        }

        $matchingProtector = @(
            $recoveryProtectors | Where-Object {
                ([string]$_.KeyProtectorId).Trim("{}") -eq $recoveryProtectorId
            }
        )

        if ($matchingProtector.Count -eq 0) {
            throw "Saved recovery key does not match an existing protector. Encryption stopped."
        }

        Write-Output "Existing recovery key file verified."
    }

    # Refresh and verify Recovery Password protector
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

    # Ensure TPM protector exists
    $tpmExists = @(
        $volume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "Tpm"
        }
    ).Count -gt 0

    if (-not $tpmExists) {
        Write-Output "Adding TPM protector..."

        Add-BitLockerKeyProtector `
            -MountPoint $drive `
            -TpmProtector `
            -ErrorAction Stop | Out-Null
    }

    # Verify both protectors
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

    # Check current encryption status
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    switch ([string]$volume.VolumeStatus) {

        "FullyDecrypted" {
            Write-Output "Starting FULL C: drive encryption using AES-256..."

            $manageBde = Join-Path $env:SystemRoot "System32\manage-bde.exe"

            # IMPORTANT:
            # -usedspaceonly is intentionally removed.
            # This requests full-volume encryption.
            $commandOutput = & $manageBde -on $drive -em aes256 -skiphardwaretest 2>&1
            $exitCode = $LASTEXITCODE

            if ($exitCode -ne 0) {
                throw "manage-bde encryption command failed. Exit code: $exitCode."
            }

            Write-Output "Full-drive encryption command submitted."
        }

        "EncryptionInProgress" {
            Write-Output "Encryption is already in progress."
        }

        "EncryptionPaused" {
            Write-Output "Encryption is paused. Resuming..."
            Resume-BitLocker -MountPoint $drive -ErrorAction Stop | Out-Null
        }

        "FullyEncrypted" {
            Write-Output "C: drive is already fully encrypted."
        }

        default {
            throw "Unexpected BitLocker volume status: $($volume.VolumeStatus)"
        }
    }

    # Report final status
    $finalVolume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    Write-Output "---------- BITLOCKER STATUS ----------"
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

    # Create temporary guest script for Azure Run Command
    $scriptPath = Join-Path $env:TEMP ("AVD-BitLocker-" + [guid]::NewGuid().ToString() + ".ps1")

    Set-Content -Path $scriptPath -Value $guestScript -Encoding UTF8 -Force

    Write-Output "Executing BitLocker script inside VM..."

    $result = Invoke-AzVMRunCommand `
        -ResourceGroupName $ResourceGroupName `
        -VMName $VMName `
        -CommandId "RunPowerShellScript" `
        -ScriptPath $scriptPath `
        -ErrorAction Stop

    foreach ($item in $result.Value) {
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
