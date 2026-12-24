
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

    $guestScript = @'
$ErrorActionPreference = "Stop"

try {
    Import-Module BitLocker -ErrorAction Stop

    $mountPoint = "C:"
    $tempFolder = "C:\Temp"
    $keyFile = Join-Path $tempFolder ("BitLocker-Recovery-" + $env:COMPUTERNAME + ".json")
    $manageBde = Join-Path $env:SystemRoot "System32\manage-bde.exe"

    # 1. Validate TPM
    $tpm = Get-Tpm -ErrorAction Stop

    if (-not $tpm.TpmPresent -or -not $tpm.TpmReady) {
        throw "TPM is not present or ready."
    }

    # 2. Prepare recovery key folder
    if (-not (Test-Path $tempFolder)) {
        New-Item -Path $tempFolder -ItemType Directory -Force | Out-Null
    }

    # 3. Get BitLocker status and existing protectors
    $volume = Get-BitLockerVolume -MountPoint $mountPoint -ErrorAction Stop

    $recoveryProtectors = @(
        $volume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword"
        }
    )

    $recoveryPassword = $null
    $recoveryProtectorId = $null
    $keyFileValid = $false

    # 4. Reuse existing verified key file, if available
    if (Test-Path $keyFile) {
        try {
            $saved = Get-Content -Path $keyFile -Raw |
                     ConvertFrom-Json -ErrorAction Stop

            $savedPassword = ([string]$saved.RecoveryPassword) -replace '\D', ''
            $savedId = ([string]$saved.RecoveryProtectorId).Trim("{}")

            $matching = @(
                $recoveryProtectors | Where-Object {
                    ([string]$_.KeyProtectorId).Trim("{}") -eq $savedId
                }
            )

            if ($savedPassword -match '^\d{48}$' -and $matching.Count -gt 0) {
                $recoveryPassword = $savedPassword
                $recoveryProtectorId = $savedId
                $keyFileValid = $true
            }
        }
        catch {
            $keyFileValid = $false
        }
    }

    # 5. If no verified file, handle existing or create new Recovery Password
    if (-not $keyFileValid) {

        if ($recoveryProtectors.Count -eq 0) {

            Write-Output "Creating Recovery Password protector..."

            $addedVolume = Add-BitLockerKeyProtector `
                -MountPoint $mountPoint `
                -RecoveryPasswordProtector `
                -WarningAction SilentlyContinue `
                -ErrorAction Stop 3>$null

            $newProtector = @(
                $addedVolume.KeyProtector | Where-Object {
                    $_.KeyProtectorType -eq "RecoveryPassword"
                }
            ) | Select-Object -Last 1

            if (-not $newProtector) {
                throw "New Recovery Password protector was not returned."
            }

            $recoveryPassword = ([string]$newProtector.RecoveryPassword) -replace '\D', ''
            $recoveryProtectorId = ([string]$newProtector.KeyProtectorId).Trim("{}")

        }
        else {

            Write-Output "Existing Recovery Password protector found."

            # Do not add a duplicate Recovery Password protector.
            if ($recoveryProtectors.Count -ne 1) {
                throw "Multiple Recovery Password protectors exist and no verified key file is available. Manual key verification is required."
            }

            $existingProtector = $recoveryProtectors[0]

            $recoveryPassword = ([string]$existingProtector.RecoveryPassword) -replace '\D', ''
            $recoveryProtectorId = ([string]$existingProtector.KeyProtectorId).Trim("{}")

            # If the cmdlet does not return the password, try manage-bde.
            if ($recoveryPassword -notmatch '^\d{48}$') {

                $bdeText = (& $manageBde -protectors -get $mountPoint 2>&1 | Out-String)

                $matches = [regex]::Matches(
                    $bdeText,
                    '(?<!\d)(?:\d{6}-){7}\d{6}(?!\d)'
                )

                if ($matches.Count -eq 1) {
                    $recoveryPassword = $matches[0].Value -replace '\D', ''
                }
            }

            if ($recoveryPassword -notmatch '^\d{48}$') {
                throw "Existing Recovery Password could not be retrieved. No duplicate protector was added."
            }
        }

        if ($recoveryPassword -notmatch '^\d{48}$') {
            throw "Recovery Password is not a valid 48-digit value."
        }

        if (-not $recoveryProtectorId) {
            throw "Recovery Protector ID is missing."
        }

        # 6. Save recovery information without displaying the password
        $keyData = [PSCustomObject]@{
            ComputerName        = $env:COMPUTERNAME
            Drive               = $mountPoint
            RecoveryPassword    = $recoveryPassword
            RecoveryProtectorId = $recoveryProtectorId
            CreatedUTC          = [DateTime]::UtcNow.ToString("yyyy-MM-ddTHH:mm:ssZ")
        }

        $keyData | ConvertTo-Json |
            Set-Content -Path $keyFile -Encoding UTF8 -Force -ErrorAction Stop

        # Restrict file access
        & icacls.exe $keyFile /inheritance:r `
            /grant:r '*S-1-5-18:F' '*S-1-5-32-544:F' | Out-Null

        if ($LASTEXITCODE -ne 0) {
            throw "Could not apply recovery file permissions."
        }

        # Verify file content
        $verify = Get-Content -Path $keyFile -Raw |
                  ConvertFrom-Json -ErrorAction Stop

        $verifyPassword = ([string]$verify.RecoveryPassword) -replace '\D', ''
        $verifyId = ([string]$verify.RecoveryProtectorId).Trim("{}")

        if (
            $verifyPassword -ne $recoveryPassword -or
            $verifyId -ne $recoveryProtectorId
        ) {
            throw "Recovery key file verification failed."
        }

        Write-Output "Recovery key file saved and verified."
    }
    else {
        Write-Output "Existing recovery key file verified."
    }

    # 7. Refresh protector information
    $volume = Get-BitLockerVolume -MountPoint $mountPoint -ErrorAction Stop

    $recoveryExists = @(
        $volume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword" -and
            ([string]$_.KeyProtectorId).Trim("{}") -eq $recoveryProtectorId
        }
    ).Count -gt 0

    if (-not $recoveryExists) {
        throw "Recovery Password protector is missing."
    }

    # 8. Add TPM protector ONLY if it does not already exist
    $tpmProtector = @(
        $volume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "Tpm"
        }
    ) | Select-Object -First 1

    if (-not $tpmProtector) {
        Write-Output "Adding TPM protector..."

        Add-BitLockerKeyProtector `
            -MountPoint $mountPoint `
            -TpmProtector `
            -ErrorAction Stop | Out-Null
    }
    else {
        Write-Output "Existing TPM protector found. Skipping duplicate addition."
    }

    # 9. Verify both protectors
    $volume = Get-BitLockerVolume -MountPoint $mountPoint -ErrorAction Stop

    $tpmProtector = @(
        $volume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "Tpm"
        }
    )

    $recoveryProtector = @(
        $volume.KeyProtector | Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword" -and
            ([string]$_.KeyProtectorId).Trim("{}") -eq $recoveryProtectorId
        }
    )

    if ($tpmProtector.Count -eq 0 -or $recoveryProtector.Count -eq 0) {
        throw "TPM or Recovery Password protector verification failed."
    }

    Write-Output "TPM protector verified."
    Write-Output "Recovery Password protector verified."

    # 10. Start full drive encryption
    $volume = Get-BitLockerVolume -MountPoint $mountPoint -ErrorAction Stop

    if ([string]$volume.VolumeStatus -eq "FullyDecrypted") {

        Write-Output "Starting FULL C: drive encryption with XTS-AES 256..."

        # No -usedspaceonly parameter.
        # No protector parameter: existing protectors are retained.
        $bdeOutput = & $manageBde -on $mountPoint -em xts_aes256 -skiphardwaretest 2>&1
        $exitCode = $LASTEXITCODE

        if ($exitCode -ne 0) {
            throw "Full drive encryption command failed. Exit code: $exitCode."
        }

        $resultMessage = "Full drive encryption command submitted."

    }
    elseif ([string]$volume.VolumeStatus -eq "EncryptionPaused") {

        Resume-BitLocker -MountPoint $mountPoint -ErrorAction Stop | Out-Null
        $resultMessage = "Existing encryption resumed."

    }
    elseif ([string]$volume.VolumeStatus -eq "EncryptionInProgress") {

        $resultMessage = "Encryption is already in progress. No new encryption started."

    }
    elseif ([string]$volume.VolumeStatus -eq "FullyEncrypted") {

        $resultMessage = "Drive is already fully encrypted. No new encryption started."

    }
    else {
        throw "Unexpected BitLocker volume status: $($volume.VolumeStatus)"
    }

    # 11. Final status
    $finalVolume = Get-BitLockerVolume -MountPoint $mountPoint -ErrorAction Stop

    [PSCustomObject]@{
        Status               = "Success"
        ComputerName         = $env:COMPUTERNAME
        VolumeStatus         = [string]$finalVolume.VolumeStatus
        ProtectionStatus     = [string]$finalVolume.ProtectionStatus
        EncryptionMethod     = [string]$finalVolume.EncryptionMethod
        EncryptionPercentage = $finalVolume.EncryptionPercentage
        RecoveryFile         = $keyFile
        Message              = $resultMessage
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

    Write-Output "Executing BitLocker script inside VM..."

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
                throw "Guest VM reported a BitLocker failure. Check the guest error above."
            }
        }
    }

    Write-Output "RunCommand execution completed."
}
catch {
    Write-Error ("RUNBOOK FAILED: " + $_.Exception.Message)
    throw
}
