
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

try {
    Import-Module BitLocker -ErrorAction Stop

    $drive = "C:"
    $folder = "C:\Temp"
    $keyFile = Join-Path $folder "BitLocker-Recovery-$env:COMPUTERNAME.txt"
    $manageBde = Join-Path $env:SystemRoot "System32\manage-bde.exe"

    New-Item -Path $folder -ItemType Directory -Force | Out-Null

    # 1. TPM validation
    $tpm = Get-Tpm -ErrorAction Stop

    if (-not $tpm.TpmPresent -or -not $tpm.TpmReady) {
        throw "TPM is not present or not ready."
    }

    Write-Output "TPM validation successful."

    # 2. Fresh VM validation
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    if ([string]$volume.VolumeStatus -ne "FullyDecrypted") {
        throw "This Runbook is only for a fully decrypted test VM."
    }

    # Do not add a duplicate TPM protector.
    $tpmProtector = @(
        $volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "Tpm" }
    )

    if ($tpmProtector.Count -gt 0) {
        throw "TPM protector already exists. Stop and review this VM before running this fresh-VM Runbook."
    }

    # 3. Find existing Recovery Password protector.
    $recoveryProtector = @(
        $volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" }
    ) | Select-Object -First 1

    if (-not $recoveryProtector) {
        Write-Output "Creating Recovery Password protector..."

        # Suppress BitLocker warning so the key is not printed in job output.
        $null = Add-BitLockerKeyProtector `
            -MountPoint $drive `
            -RecoveryPasswordProtector `
            -WarningAction SilentlyContinue `
            -ErrorAction Stop

        $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

        $recoveryProtector = @(
            $volume.KeyProtector |
            Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" }
        ) | Select-Object -First 1
    }
    else {
        Write-Output "Existing Recovery Password protector found."
    }

    if (-not $recoveryProtector) {
        throw "Recovery Password protector could not be found."
    }

    $protectorId = ([string]$recoveryProtector.KeyProtectorId).Trim("{}")

    if ([string]::IsNullOrWhiteSpace($protectorId)) {
        throw "Recovery Password protector ID is missing."
    }

    # 4. Read Recovery Password from manage-bde output.
    # Capture output internally; never print it to the Automation job.
    $protectorOutput = & $manageBde -protectors -get $drive 2>&1 |
                       Out-String

    $commandExitCode = $LASTEXITCODE

    if ($commandExitCode -ne 0) {
        throw "Could not read BitLocker protectors using manage-bde."
    }

    $pattern = '(?is)Numerical Password:\s*ID:\s*\{?(?<id>[0-9a-f]{8}-(?:[0-9a-f]{4}-){3}[0-9a-f]{12})\}?\s*Password:\s*(?<password>(?:\d{6}-){7}\d{6})'

    $matches = [regex]::Matches($protectorOutput, $pattern)

    $recoveryPassword = $null

    foreach ($item in $matches) {
        $foundId = $item.Groups["id"].Value.Trim("{}")

        if ($foundId -ieq $protectorId) {
            $recoveryPassword = $item.Groups["password"].Value.Replace("-", "")
            break
        }
    }

    if ([string]::IsNullOrWhiteSpace($recoveryPassword) -or
        $recoveryPassword -notmatch '^\d{48}$') {
        throw "Could not retrieve a valid 48-digit password matching the Recovery Password protector ID. No encryption started."
    }

    Write-Output "Recovery Password and Protector ID matched."

    # 5. Save Recovery Key file.
    $keyText = @"
ComputerName=$env:COMPUTERNAME
Drive=$drive
KeyProtectorId=$protectorId
RecoveryPassword=$recoveryPassword
CreatedUTC=$([DateTime]::UtcNow.ToString("yyyy-MM-ddTHH:mm:ssZ"))
"@

    Set-Content -LiteralPath $keyFile -Value $keyText -Encoding UTF8 -Force

    # Restrict file permissions to SYSTEM and local Administrators.
    & icacls.exe $keyFile /inheritance:r /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Could not secure Recovery Key file permissions."
    }

    $savedText = Get-Content -LiteralPath $keyFile -Raw

    if ($savedText -notmatch [regex]::Escape($protectorId) -or
        $savedText -notmatch [regex]::Escape($recoveryPassword)) {
        throw "Recovery Key file verification failed."
    }

    Write-Output "Recovery Key file created and verified."
    Write-Output "Recovery Password will not be displayed in job output."

    # 6. Final protector check before encryption.
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    $recoveryExists = @(
        $volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" }
    ).Count -gt 0

    $tpmExists = @(
        $volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "Tpm" }
    ).Count -gt 0

    if (-not $recoveryExists -or $tpmExists) {
        throw "Protector validation failed. Encryption not started."
    }

    # 7. Enable full-volume encryption.
    # TPM protector is added by Enable-BitLocker.
    # UsedSpaceOnly is intentionally omitted.
    Write-Output "Starting FULL C: drive encryption using XTS-AES 256..."

    $enableResult = Enable-BitLocker `
        -MountPoint $drive `
        -EncryptionMethod XtsAes256 `
        -TpmProtector `
        -SkipHardwareTest `
        -ErrorAction Stop

    $finalVolume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    [PSCustomObject]@{
        Status               = "Success"
        ComputerName         = $env:COMPUTERNAME
        VolumeStatus         = [string]$finalVolume.VolumeStatus
        ProtectionStatus     = [string]$finalVolume.ProtectionStatus
        EncryptionPercentage = $finalVolume.EncryptionPercentage
        EncryptionMethod     = [string]$finalVolume.EncryptionMethod
        RecoveryFile         = $keyFile
        Message              = "Full-volume encryption command completed."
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
