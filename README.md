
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
                   -Name $VMName -ErrorAction Stop

    Write-Output "Target VM verified: $VMName"

    $guestScript = @'
$ErrorActionPreference = "Stop"

try {
    Import-Module BitLocker -ErrorAction Stop

    $drive = "C:"
    $folder = "C:\Temp"
    $keyFile = Join-Path $folder "BitLocker-Recovery-$env:COMPUTERNAME.txt"

    New-Item -Path $folder -ItemType Directory -Force | Out-Null

    # 1. TPM validation
    $tpm = Get-Tpm -ErrorAction Stop

    if (-not $tpm.TpmPresent -or -not $tpm.TpmReady) {
        throw "TPM is not present or not ready."
    }

    Write-Output "TPM validation successful."

    # 2. Check current BitLocker state
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    if ($volume.VolumeStatus -ne "FullyDecrypted") {
        throw "This Runbook is intended only for a fresh, fully decrypted test VM."
    }

    if ($volume.KeyProtector.Count -gt 0) {
        throw "Existing key protectors detected. Stop and review this fresh VM before proceeding."
    }

    # 3. Create Recovery Password protector
    Write-Output "Creating Recovery Password protector..."

    $added = Add-BitLockerKeyProtector `
        -MountPoint $drive `
        -RecoveryPasswordProtector `
        -ErrorAction Stop

    $recovery = @(
        $added.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" }
    ) | Select-Object -First 1

    if (-not $recovery -or
        [string]$recovery.RecoveryPassword -notmatch '^\d{48}$') {
        throw "Recovery Password was not returned by BitLocker."
    }

    $password = [string]$recovery.RecoveryPassword
    $protectorId = ([string]$recovery.KeyProtectorId).Trim("{}")

    if ([string]::IsNullOrWhiteSpace($protectorId)) {
        throw "Recovery protector ID is missing."
    }

    Write-Output "Recovery Password protector created."

    # 4. Save recovery key locally
    $keyText = @"
ComputerName=$env:COMPUTERNAME
Drive=$drive
KeyProtectorId=$protectorId
RecoveryPassword=$password
CreatedUTC=$([DateTime]::UtcNow.ToString("yyyy-MM-ddTHH:mm:ssZ"))
"@

    Set-Content -LiteralPath $keyFile -Value $keyText -Encoding UTF8 -Force

    & icacls.exe $keyFile /inheritance:r /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Recovery file permissions could not be secured."
    }

    $saved = Get-Content -LiteralPath $keyFile -Raw

    if ($saved -notmatch [regex]::Escape($password) -or
        $saved -notmatch [regex]::Escape($protectorId)) {
        throw "Recovery key file verification failed."
    }

    Write-Output "Recovery key file created and verified."

    # 5. Add TPM protector only once
    $volume = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    $tpmProtector = @(
        $volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "Tpm" }
    )

    if ($tpmProtector.Count -eq 0) {
        Add-BitLockerKeyProtector `
            -MountPoint $drive `
            -TpmProtector `
            -ErrorAction Stop | Out-Null
    }

    Write-Output "TPM protector verified."

    # 6. Start FULL drive encryption
    # No -usedspaceonly parameter is specified.
    # Existing protectors are retained.
    $manageBde = Join-Path $env:SystemRoot "System32\manage-bde.exe"

    Write-Output "Starting FULL C: drive encryption with XTS-AES 256..."

    $commandOutput = & $manageBde -on $drive -em xts_aes256 -skiphardwaretest 2>&1
    $exitCode = $LASTEXITCODE

    if ($exitCode -ne 0) {
        throw "Full drive encryption command failed. Exit code: $exitCode"
    }

    $final = Get-BitLockerVolume -MountPoint $drive -ErrorAction Stop

    [PSCustomObject]@{
        Status               = "Success"
        ComputerName         = $env:COMPUTERNAME
        VolumeStatus         = [string]$final.VolumeStatus
        ProtectionStatus     = [string]$final.ProtectionStatus
        EncryptionPercentage = $final.EncryptionPercentage
        EncryptionMethod     = [string]$final.EncryptionMethod
        RecoveryFile         = $keyFile
        Message              = "Full drive encryption command completed."
    } | ConvertTo-Json -Compress
}
catch {
    [PSCustomObject]@{
        Status = "Failed"
        ComputerName = $env:COMPUTERNAME
        Error = $_.Exception.Message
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
        throw "Guest VM command returned status: $($result.Status)"
    }

    Write-Output "Guest VM command execution completed."
}
catch {
    Write-Error ("Runbook failed: " + $_.Exception.Message)
    throw
}
