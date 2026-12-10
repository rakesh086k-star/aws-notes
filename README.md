
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

# ---------------------------------------
# 1. Connect to Azure
# ---------------------------------------

Write-Output "Connecting to Azure using Managed Identity..."

Connect-AzAccount -Identity | Out-Null

Write-Output "Azure connection successful."

# ---------------------------------------
# 2. Guest VM PowerShell script
# ---------------------------------------

$GuestScript = @'
$ErrorActionPreference = "Stop"

$Drive = "C:"
$Folder = "C:\Temp"
$File = Join-Path $Folder (
    "BitLocker-Recovery-" + $env:COMPUTERNAME + ".txt"
)

Write-Output "Checking TPM status..."

$tpm = Get-Tpm

if (-not $tpm.TpmPresent -or -not $tpm.TpmReady) {
    throw "TPM is not present or not ready."
}

Write-Output "TPM validation successful."

# Check BitLocker availability
$volume = Get-BitLockerVolume -MountPoint $Drive

# Check existing Recovery Password protector
$recovery = $volume.KeyProtector |
    Where-Object {
        $_.KeyProtectorType -eq "RecoveryPassword"
    } |
    Select-Object -First 1

# Create Recovery Password protector if missing
if (-not $recovery) {

    Write-Output "Creating Recovery Password Protector..."

    Add-BitLockerKeyProtector `
        -MountPoint $Drive `
        -RecoveryPasswordProtector `
        -ErrorAction Stop

    $volume = Get-BitLockerVolume -MountPoint $Drive

    $recovery = $volume.KeyProtector |
        Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword"
        } |
        Select-Object -First 1
}

if (-not $recovery -or -not $recovery.RecoveryPassword) {
    throw "Recovery Password generation failed."
}

# Ensure TPM protector exists
$volume = Get-BitLockerVolume -MountPoint $Drive

$tpmProtector = $volume.KeyProtector |
    Where-Object {
        $_.KeyProtectorType -eq "Tpm"
    }

if (-not $tpmProtector) {

    Add-BitLockerKeyProtector `
        -MountPoint $Drive `
        -TpmProtector `
        -ErrorAction Stop
}

# Create local recovery folder
New-Item -Path $Folder -ItemType Directory -Force |
    Out-Null

# Save recovery key before starting encryption
$content = @"
Computer Name: $env:COMPUTERNAME
Drive: $Drive
Recovery Password: $($recovery.RecoveryPassword)
Protector ID: $($recovery.KeyProtectorId)
Generated: $(Get-Date -Format "yyyy-MM-dd HH:mm:ss")
"@

Set-Content -Path $File -Value $content -Encoding ASCII

# Restrict recovery file permissions
& icacls.exe $File /inheritance:r `
    /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F" |
    Out-Null

if ($LASTEXITCODE -ne 0) {
    throw "Could not restrict recovery file permissions."
}

Write-Output "Recovery file created at C:\Temp."

# Enable BitLocker if volume is not encrypted
$volume = Get-BitLockerVolume -MountPoint $Drive

if ($volume.VolumeStatus -eq "FullyDecrypted") {

    Write-Output "Starting BitLocker encryption..."

    Enable-BitLocker `
        -MountPoint $Drive `
        -EncryptionMethod XtsAes256 `
        -UsedSpaceOnly `
        -TpmProtector `
        -SkipHardwareTest `
        -ErrorAction Stop
}
elseif ($volume.VolumeStatus -eq "EncryptionInProgress") {

    Write-Output "Encryption is already in progress."
}
elseif ($volume.ProtectionStatus -eq "Off") {

    Resume-BitLocker -MountPoint $Drive
}

# Final validation
$final = Get-BitLockerVolume -MountPoint $Drive

Write-Output "--------------------------------"
Write-Output "BITLOCKER EXECUTION RESULT"
Write-Output "--------------------------------"
Write-Output "Computer: $env:COMPUTERNAME"
Write-Output "Volume: $Drive"
Write-Output "Volume Status: $($final.VolumeStatus)"
Write-Output "Protection Status: $($final.ProtectionStatus)"
Write-Output "Encryption Percentage: $($final.EncryptionPercentage)"
Write-Output "Recovery File: $File"
Write-Output "--------------------------------"

'@

# ---------------------------------------
# 3. Execute script on target VM
# ---------------------------------------

Write-Output "Executing BitLocker on $VMName..."

$result = Invoke-AzVMRunCommand `
    -ResourceGroupName $ResourceGroupName `
    -VMName $VMName `
    -CommandId "RunPowerShellScript" `
    -ScriptString $GuestScript `
    -ErrorAction Stop

# Display output without recovery password

foreach ($item in $result.Value) {
    Write-Output $item.Message
}

Write-Output "Runbook execution finished."
