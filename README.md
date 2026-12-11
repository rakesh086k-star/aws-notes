
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

# Maximum wait: 80 minutes
$TimeoutMinutes = 80
$PollSeconds = 120

Write-Output "Connecting to Azure using Managed Identity..."

Connect-AzAccount -Identity -ErrorAction Stop | Out-Null

Write-Output "Connected successfully."
Write-Output "Target VM: $VMName"
Write-Output "Resource Group: $ResourceGroupName"

# Guest script: start full-volume encryption
$StartGuestScript = @'
$ErrorActionPreference = "Stop"

try {
    $MountPoint = "C:"
    $TempPath = "C:\Temp"

    if (!(Test-Path $TempPath)) {
        New-Item -Path $TempPath -ItemType Directory -Force |
            Out-Null
    }

    $Volume = Get-BitLockerVolume -MountPoint $MountPoint

    # Do not add another TPM protector.
    $TpmProtector = @(
        $Volume.KeyProtector |
        Where-Object {
            $_.KeyProtectorType -eq "Tpm"
        }
    )

    if ($TpmProtector.Count -eq 0) {
        throw "Existing TPM protector was not found. Encryption not started."
    }

    # Preserve existing recovery passwords before any change.
    $ExistingRecovery = @(
        $Volume.KeyProtector |
        Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword" -and
            $_.RecoveryPassword
        }
    )

    if ($Volume.VolumeStatus -eq "FullyDecrypted") {

        Write-Output "Starting full C drive encryption..."

        # Use Recovery Password protector.
        # Existing TPM protector is retained.
        # No UsedSpaceOnly parameter: full-volume encryption.
        Enable-BitLocker `
            -MountPoint $MountPoint `
            -EncryptionMethod XtsAes256 `
            -RecoveryPasswordProtector `
            -SkipHardwareTest `
            -ErrorAction Stop |
            Out-Null
    }
    elseif ($Volume.VolumeStatus -eq "EncryptionPaused") {
        Resume-BitLocker -MountPoint $MountPoint -ErrorAction Stop
    }

    # Read volume again after starting encryption.
    $Volume = Get-BitLockerVolume -MountPoint $MountPoint

    $RecoveryProtectors = @(
        $Volume.KeyProtector |
        Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword" -and
            $_.RecoveryPassword
        }
    )

    if ($RecoveryProtectors.Count -eq 0) {
        throw "No readable Recovery Password protector found."
    }

    # Save recovery passwords locally.
    $RecoveryFile = Join-Path $TempPath (
        "BitLocker-Recovery-{0}.txt" -f $env:COMPUTERNAME
    )

    $FileContent = @(
        "Computer: $env:COMPUTERNAME"
        "Drive: C:"
        "Encryption Method: XTS-AES 256"
        "Date: $(Get-Date)"
        ""
    )

    foreach ($Protector in $RecoveryProtectors) {
        $FileContent += "Protector ID: $($Protector.KeyProtectorId)"
        $FileContent += "Recovery Password: $($Protector.RecoveryPassword)"
        $FileContent += ""
    }

    Set-Content -LiteralPath $RecoveryFile `
        -Value $FileContent `
        -Encoding ASCII `
        -ErrorAction Stop

    if (!(Test-Path $RecoveryFile) -or
        (Get-Item $RecoveryFile).Length -eq 0) {
        throw "Recovery file was not saved correctly."
    }

    # Restrict file access to SYSTEM and local Administrators.
    & icacls.exe $RecoveryFile /inheritance:r `
        /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Could not secure Recovery Password file ACL."
    }

    $Volume = Get-BitLockerVolume -MountPoint $MountPoint

    $Percent = [math]::Round(
        [double]$Volume.EncryptionPercentage, 1
    )

    Write-Output (
        "BITLOCKER_STATUS|{0}|{1}|{2}" -f
        $Volume.VolumeStatus,
        $Percent,
        $Volume.ProtectionStatus
    )

    Write-Output "Recovery file saved locally. Key not displayed."
}
catch {
    Write-Output "BITLOCKER_ERROR|$($_.Exception.Message)"
    throw
}
'@

# Guest script: status check only; does not add protectors.
$StatusGuestScript = @'
$ErrorActionPreference = "Stop"

try {
    $Volume = Get-BitLockerVolume -MountPoint "C:"

    if ($Volume.VolumeStatus -eq "EncryptionPaused") {
        Resume-BitLocker -MountPoint "C:" -ErrorAction Stop
        $Volume = Get-BitLockerVolume -MountPoint "C:"
    }

    $Percent = [math]::Round(
        [double]$Volume.EncryptionPercentage, 1
    )

    Write-Output (
        "BITLOCKER_STATUS|{0}|{1}|{2}" -f
        $Volume.VolumeStatus,
        $Percent,
        $Volume.ProtectionStatus
    )
}
catch {
    Write-Output "BITLOCKER_ERROR|$($_.Exception.Message)"
    throw
}
'@

function Get-GuestBitLockerStatus {
    param([string]$Script)

    $Result = Invoke-AzVMRunCommand `
        -ResourceGroupName $ResourceGroupName `
        -VMName $VMName `
        -CommandId "RunPowerShellScript" `
        -ScriptString $Script `
        -ErrorAction Stop

    $Messages = ($Result.Value | ForEach-Object {
        $_.Message
    }) -join "`n"

    if ($Messages -match "BITLOCKER_ERROR\|([^\r\n]+)") {
        throw "Guest VM BitLocker error: $($Matches[1])"
    }

    $Match = [regex]::Match(
        $Messages,
        'BITLOCKER_STATUS\|([^|\r\n]+)\|([0-9.]+)\|([^|\r\n]+)'
    )

    if (!$Match.Success) {
        throw "Guest VM did not return a valid BitLocker status. Output: $Messages"
    }

    return [PSCustomObject]@{
        VolumeStatus     = $Match.Groups[1].Value.Trim()
        EncryptionPct   = [double]$Match.Groups[2].Value
        ProtectionStatus = $Match.Groups[3].Value.Trim()
    }
}

Write-Output "Starting BitLocker operation inside guest VM..."

# Start encryption once.
$Status = Get-GuestBitLockerStatus -Script $StartGuestScript

Write-Output "Initial status: $($Status.VolumeStatus)"
Write-Output "Initial encryption: $($Status.EncryptionPct)%"
Write-Output "Protection: $($Status.ProtectionStatus)"

$Deadline = (Get-Date).AddMinutes($TimeoutMinutes)

while (
    $Status.VolumeStatus -ne "FullyEncrypted" -or
    $Status.EncryptionPct -lt 100 -or
    $Status.ProtectionStatus -ne "On"
) {
    if ((Get-Date) -ge $Deadline) {
        throw (
            "Encryption is not fully complete within $TimeoutMinutes minutes. " +
            "Current status: $($Status.VolumeStatus), " +
            "Percentage: $($Status.EncryptionPct)%, " +
            "Protection: $($Status.ProtectionStatus). " +
            "Encryption may continue in the VM."
        )
    }

    Write-Output "Encryption in progress: $($Status.EncryptionPct)%"

    Start-Sleep -Seconds $PollSeconds

    $Status = Get-GuestBitLockerStatus -Script $StatusGuestScript
}

Write-Output "--------------------------------------"
Write-Output "SUCCESS: FULL BITLOCKER ENCRYPTION"
Write-Output "VM: $VMName"
Write-Output "Drive: C:"
Write-Output "Encryption: 100%"
Write-Output "Encryption Method: XTS-AES 256"
Write-Output "Protection Status: On"
Write-Output "Recovery file: C:\Temp"
Write-Output "--------------------------------------"
