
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

    $null = Get-AzVM -ResourceGroupName $ResourceGroupName `
                     -Name $VMName -ErrorAction Stop

    Write-Output "Target VM verified: $VMName"

    $guestScript = @'
$ErrorActionPreference = "Stop"
$tpmRemoved = $false

try {
    Import-Module BitLocker -ErrorAction Stop

    $drive = "C:"
    $folder = "C:\Temp"
    $keyFile = Join-Path $folder "BitLocker-Recovery-$env:COMPUTERNAME.txt"
    $manageBde = Join-Path $env:SystemRoot "System32\manage-bde.exe"

    New-Item -Path $folder -ItemType Directory -Force | Out-Null

    # 1. Validate TPM
    $tpm = Get-Tpm -ErrorAction Stop

    if (-not $tpm.TpmPresent -or -not $tpm.TpmReady) {
        throw "TPM is not present or not ready."
    }

    # 2. Read current BitLocker volume
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    # If encryption is already running, do not start it again.
    if ([string]$volume.VolumeStatus -eq "EncryptionInProgress") {
        [PSCustomObject]@{
            Status               = "InProgress"
            ComputerName         = $env:COMPUTERNAME
            VolumeStatus         = [string]$volume.VolumeStatus
            EncryptionPercentage = $volume.EncryptionPercentage
            EncryptionMethod     = [string]$volume.EncryptionMethod
            Message              = "Encryption is already running."
        } | ConvertTo-Json -Compress
        exit 0
    }

    if ([string]$volume.VolumeStatus -eq "FullyEncrypted") {
        [PSCustomObject]@{
            Status               = "AlreadyEncrypted"
            ComputerName         = $env:COMPUTERNAME
            VolumeStatus         = [string]$volume.VolumeStatus
            ProtectionStatus     = [string]$volume.ProtectionStatus
            EncryptionPercentage = $volume.EncryptionPercentage
            EncryptionMethod     = [string]$volume.EncryptionMethod
            Message              = "C: drive is already fully encrypted."
        } | ConvertTo-Json -Compress
        exit 0
    }

    if ([string]$volume.VolumeStatus -ne "FullyDecrypted") {
        throw "Unexpected volume state: $($volume.VolumeStatus). No changes made."
    }

    # 3. Find or create Recovery Password protector
    $recoveryProtectors = @(
        $volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" }
    )

    if ($recoveryProtectors.Count -eq 0) {
        Write-Output "Creating Recovery Password protector..."

        $added = Add-BitLockerKeyProtector `
            -MountPoint $drive `
            -RecoveryPasswordProtector `
            -WarningAction SilentlyContinue `
            -ErrorAction Stop

        $recoveryProtectors = @(
            $added.KeyProtector |
            Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" }
        )
    }

    if ($recoveryProtectors.Count -eq 0) {
        throw "Recovery Password protector could not be created or found."
    }

    $recoveryProtector = $recoveryProtectors[0]
    $protectorId = ([string]$recoveryProtector.KeyProtectorId).Trim("{}")

    if ([string]::IsNullOrWhiteSpace($protectorId)) {
        throw "Recovery Password Protector ID is missing."
    }

    # 4. Read and validate existing recovery file first
    $recoveryPassword = $null

    if (Test-Path -LiteralPath $keyFile) {
        $fileText = Get-Content -LiteralPath $keyFile -Raw

        $fileIdMatch = [regex]::Match(
            $fileText,
            '(?im)^KeyProtectorId=(?<id>[0-9a-f-]{36})\s*$'
        )

        $filePasswordMatch = [regex]::Match(
            $fileText,
            '(?im)^RecoveryPassword=(?<password>\d{48})\s*$'
        )

        if ($fileIdMatch.Success -and $filePasswordMatch.Success) {
            $fileId = $fileIdMatch.Groups["id"].Value.Trim("{}")
            if ($fileId -ieq $protectorId) {
                $recoveryPassword = $filePasswordMatch.Groups["password"].Value
            }
        }
    }

    # If file does not match, retrieve the password for the active protector.
    if ([string]::IsNullOrWhiteSpace($recoveryPassword)) {
        $protectorOutput = & $manageBde -protectors -get $drive 2>&1
        $bdeExitCode = $LASTEXITCODE
        $protectorText = $protectorOutput | Out-String

        if ($bdeExitCode -ne 0) {
            throw "Could not read the active BitLocker Recovery Password protector."
        }

        $pattern = '(?is)Numerical Password:\s*ID:\s*\{?(?<id>[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12})\}?\s*Password:\s*(?<password>(?:\d{6}-){7}\d{6})'

        $protectorMatches = [regex]::Matches($protectorText, $pattern)

        foreach ($item in $protectorMatches) {
            $foundId = $item.Groups["id"].Value.Trim("{}")

            if ($foundId -ieq $protectorId) {
                $recoveryPassword = $item.Groups["password"].Value.Replace("-", "")
                break
            }
        }
    }

    if ([string]::IsNullOrWhiteSpace($recoveryPassword) -or
        $recoveryPassword -notmatch '^\d{48}$') {
        throw "Could not retrieve a valid 48-digit Recovery Password matching the active protector. Encryption not started."
    }

    # 5. Save and verify Recovery Key file
    $keyText = @"
ComputerName=$env:COMPUTERNAME
Drive=$drive
KeyProtectorId=$protectorId
RecoveryPassword=$recoveryPassword
CreatedUTC=$([DateTime]::UtcNow.ToString("yyyy-MM-ddTHH:mm:ssZ"))
"@

    Set-Content -LiteralPath $keyFile -Value $keyText -Encoding UTF8 -Force

    & icacls.exe $keyFile /inheritance:r /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Could not secure Recovery Key file permissions."
    }

    $savedText = Get-Content -LiteralPath $keyFile -Raw

    if ($savedText -notmatch [regex]::Escape($protectorId) -or
        $savedText -notmatch [regex]::Escape($recoveryPassword)) {
        throw "Recovery Key file verification failed."
    }

    Write-Output "Recovery Key file verified. Password will not be displayed."

    # 6. Confirm the recovery protector is still present
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    $recoveryExists = @(
        $volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" }
    ).Count -gt 0

    if (-not $recoveryExists) {
        throw "Recovery Password protector is missing. Encryption not started."
    }

    # 7. Remove existing TPM protector only after recovery file verification.
    # Enable-BitLocker below will establish the TPM protector for encryption.
    $existingTpm = @(
        $volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "Tpm" }
    )

    foreach ($protector in $existingTpm) {
        Remove-BitLockerKeyProtector `
            -MountPoint $drive `
            -KeyProtectorId $protector.KeyProtectorId `
            -ErrorAction Stop
        $tpmRemoved = $true
    }

    # 8. Start FULL volume encryption.
    # UsedSpaceOnly is deliberately omitted.
    Write-Output "Starting full C: drive encryption with XTS-AES 256..."

    $null = Enable-BitLocker `
        -MountPoint $drive `
        -EncryptionMethod XtsAes256 `
        -TpmProtector `
        -SkipHardwareTest `
        -ErrorAction Stop

    # 9. Verify final protectors and encryption state
    $finalVolume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    $finalRecoveryExists = @(
        $finalVolume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" }
    ).Count -gt 0

    $finalTpmExists = @(
        $finalVolume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "Tpm" }
    ).Count -gt 0

    if (-not $finalRecoveryExists -or -not $finalTpmExists) {
        throw "Encryption command returned, but TPM or Recovery Password protector verification failed."
    }

    [PSCustomObject]@{
        Status               = "Success"
        ComputerName         = $env:COMPUTERNAME
        VolumeStatus         = [string]$finalVolume.VolumeStatus
        ProtectionStatus     = [string]$finalVolume.ProtectionStatus
        EncryptionPercentage = $finalVolume.EncryptionPercentage
        EncryptionMethod     = [string]$finalVolume.EncryptionMethod
        RecoveryFile         = $keyFile
        TPMProtector         = "Present"
        RecoveryProtector    = "Present"
        Message              = "Full-volume BitLocker encryption was initiated."
    } | ConvertTo-Json -Compress
}
catch {
    # If the encryption start failed after TPM removal, restore TPM protector.
    if ($tpmRemoved) {
        try {
            $currentVolume = Get-BitLockerVolume -MountPoint "C:" -ErrorAction Stop
            $currentTpm = @(
                $currentVolume.KeyProtector |
                Where-Object { $_.KeyProtectorType -eq "Tpm" }
            )

            if ($currentTpm.Count -eq 0) {
                $null = Add-BitLockerKeyProtector `
                    -MountPoint "C:" `
                    -TpmProtector `
                    -WarningAction SilentlyContinue `
                    -ErrorAction Stop
            }
        }
        catch {
            Write-Output "WARNING: TPM protector restoration needs review."
        }
    }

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
                throw "Guest BitLocker script reported failure. Review the guest error above."
            }
        }
    }

    if ($result.Status -and $result.Status -ne "Succeeded") {
        throw "Azure VM Run Command status: $($result.Status)"
    }

    Write-Output "Guest VM command execution completed."
}
catch {
    Write-Error ("Runbook failed: " + $_.Exception.Message)
    throw
}
