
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
    Write-Output "Executing BitLocker script inside VM..."

    $guestScript = @'
$ErrorActionPreference = "Stop"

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

    Write-Output "TPM validation successful."

    # 2. Read current volume status
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    if ([string]$volume.VolumeType -ne "OperatingSystem") {
        throw "C: is not identified as the Operating System volume."
    }

    # 3. Ensure Recovery Password protector exists
    $recoveryProtector = @(
        $volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" }
    ) | Select-Object -First 1

    if (-not $recoveryProtector) {
        Write-Output "Creating Recovery Password protector..."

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
        throw "Recovery Password Protector ID is missing."
    }

    # 4. Ensure TPM protector exists. Do not create duplicates.
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    $tpmProtector = @(
        $volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "Tpm" }
    )

    if ($tpmProtector.Count -eq 0) {
        Write-Output "Creating TPM protector..."

        $null = Add-BitLockerKeyProtector `
            -MountPoint $drive `
            -TpmProtector `
            -ErrorAction Stop
    }
    else {
        Write-Output "Existing TPM protector found."
    }

    # 5. Read Recovery Password internally from manage-bde
    $protectorOutput = & $manageBde -protectors -get $drive 2>&1 |
                       Out-String

    $commandExitCode = $LASTEXITCODE

    if ($commandExitCode -ne 0) {
        throw "Could not read BitLocker protector details."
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

    if ($recoveryPassword -notmatch '^\d{48}$') {
        throw "Could not retrieve a valid Recovery Password matching the protector ID. Encryption not started."
    }

    Write-Output "Recovery Password and Protector ID matched."

    # 6. Save and secure Recovery Key file
    $keyText = @"
ComputerName=$env:COMPUTERNAME
Drive=$drive
KeyProtectorId=$protectorId
RecoveryPassword=$recoveryPassword
CreatedUTC=$([DateTime]::UtcNow.ToString("yyyy-MM-ddTHH:mm:ssZ"))
"@

    Set-Content -LiteralPath $keyFile -Value $keyText -Encoding UTF8 -Force

    & icacls.exe $keyFile /inheritance:r `
        /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Could not secure Recovery Key file permissions."
    }

    $savedText = Get-Content -LiteralPath $keyFile -Raw

    if ($savedText -notmatch [regex]::Escape("KeyProtectorId=$protectorId") -or
        $savedText -notmatch [regex]::Escape("RecoveryPassword=$recoveryPassword")) {
        throw "Recovery Key file verification failed."
    }

    $recoveryPassword = $null
    $keyText = $null
    $savedText = $null
    $protectorOutput = $null

    Write-Output "Recovery Key file created and verified."
    Write-Output "Recovery Password will not be displayed in job output."

    # 7. Final protector validation
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    $recoveryExists = @(
        $volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" }
    ).Count -gt 0

    $tpmExists = @(
        $volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "Tpm" }
    ).Count -gt 0

    if (-not $recoveryExists -or -not $tpmExists) {
        throw "Required TPM or Recovery Password protector is missing."
    }

    Write-Output "TPM and Recovery Password protectors verified."

    # 8. Start or resume FULL C: encryption
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop
    $volumeStatus = [string]$volume.VolumeStatus

    if ($volumeStatus -eq "FullyDecrypted") {
        Write-Output "Starting FULL C: encryption using XTS-AES 256..."

        # No -usedspaceonly: encrypts the full volume.
        & $manageBde -on $drive -em xts_aes256 -skiphardwaretest

        if ($LASTEXITCODE -ne 0) {
            throw "manage-bde encryption command failed with exit code $LASTEXITCODE."
        }
    }
    elseif ($volumeStatus -eq "EncryptionInProgress") {
        Write-Output "Encryption is already in progress. No new encryption command required."
    }
    elseif ($volumeStatus -eq "EncryptionPaused") {
        Resume-BitLocker -MountPoint $drive -ErrorAction Stop
        Write-Output "Paused encryption resumed."
    }
    elseif ($volumeStatus -eq "FullyEncrypted") {
        Write-Output "C: drive is already fully encrypted."
    }
    else {
        throw "Unexpected BitLocker volume status: $volumeStatus"
    }

    # 9. Return final status without exposing the recovery password
    $finalVolume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    [PSCustomObject]@{
        Status                = "Success"
        ComputerName          = $env:COMPUTERNAME
        VolumeStatus          = [string]$finalVolume.VolumeStatus
        ProtectionStatus      = [string]$finalVolume.ProtectionStatus
        EncryptionPercentage  = $finalVolume.EncryptionPercentage
        EncryptionMethod      = [string]$finalVolume.EncryptionMethod
        RecoveryFile          = $keyFile
        Message               = "Encryption command completed. Check progress until FullyEncrypted."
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

    $allMessages = ($result.Value | ForEach-Object { $_.Message }) -join "`n"

    if ($allMessages) {
        Write-Output $allMessages
    }

    if ($allMessages -match '"Status"\s*:\s*"Failed"') {
        throw "Guest BitLocker script reported failure. Review the error above."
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
