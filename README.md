
param (
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

try {
    # Step 1: Connect using Automation Account Managed Identity
    Connect-AzAccount -Identity -ErrorAction Stop | Out-Null

    Write-Output "Connected to Azure using Managed Identity."
    Write-Output "Target VM: $VMName"
    Write-Output "Resource Group: $ResourceGroupName"

    # Step 2: Guest VM script
    $guestScript = @'
$ErrorActionPreference = "Stop"

try {
    # Validate TPM
    $tpm = Get-Tpm

    if (-not $tpm.TpmPresent -or -not $tpm.TpmReady) {
        throw "TPM is not present or not ready."
    }

    # Check C drive
    $volume = Get-BitLockerVolume -MountPoint "C:"

    if ($volume.VolumeStatus -ne "FullyDecrypted") {
        throw "C: must be FullyDecrypted before starting this fresh encryption process. Current status: $($volume.VolumeStatus)"
    }

    # Create Recovery Password protector
    $recovery = $volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" }

    if (-not $recovery) {
        Add-BitLockerKeyProtector -MountPoint "C:" `
            -RecoveryPasswordProtector -ErrorAction Stop | Out-Null
    }

    # Read Recovery Password protector
    $volume = Get-BitLockerVolume -MountPoint "C:"

    $recovery = $volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    if (-not $recovery -or -not $recovery.RecoveryPassword) {
        throw "Recovery Password could not be obtained."
    }

    # Save Recovery Key in C:\Temp
    $folder = "C:\Temp"
    New-Item -Path $folder -ItemType Directory -Force | Out-Null

    $file = Join-Path $folder "BitLocker-Recovery-$env:COMPUTERNAME.txt"

    @"
Computer Name: $env:COMPUTERNAME
Drive: C:
Recovery Key ID: $($recovery.KeyProtectorId)
Recovery Password: $($recovery.RecoveryPassword)
Created: $(Get-Date)
"@ | Set-Content -Path $file -Encoding ASCII -Force

    # Restrict recovery file access
    & icacls.exe $file /inheritance:r /grant:r `
        "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Could not secure Recovery Key file permissions."
    }

    if (-not (Test-Path $file) -or (Get-Item $file).Length -eq 0) {
        throw "Recovery Key file verification failed."
    }

    # Start FULL volume encryption.
    # Do NOT add -UsedSpaceOnly.
    # TPM protector is created by this command.
    Enable-BitLocker -MountPoint "C:" `
        -EncryptionMethod XtsAes256 `
        -TpmProtector `
        -SkipHardwareTest `
        -ErrorAction Stop | Out-Null

    # Read encryption status
    $result = Get-BitLockerVolume -MountPoint "C:"

    [PSCustomObject]@{
        Status                = "Encryption command submitted"
        ComputerName          = $env:COMPUTERNAME
        Drive                 = "C:"
        VolumeStatus          = $result.VolumeStatus
        EncryptionPercentage  = $result.EncryptionPercentage
        EncryptionMethod      = $result.EncryptionMethod
        ProtectionStatus      = $result.ProtectionStatus
        RecoveryFile          = $file
        RecoveryFileVerified  = $true
    } | ConvertTo-Json -Compress

    exit 0
}
catch {
    Write-Output ("GUEST_ERROR: " + $_.Exception.Message)
    exit 1
}
'@

    # Step 3: Execute inside target Azure VM
    Write-Output "Starting BitLocker operation inside guest VM..."

    $runResult = Invoke-AzVMRunCommand `
        -ResourceGroupName $ResourceGroupName `
        -VMName $VMName `
        -CommandId "RunPowerShellScript" `
        -ScriptString $guestScript `
        -ErrorAction Stop

    # Step 4: Display guest output
    foreach ($item in $runResult.Value) {
        Write-Output $item.Message
    }

    if ($runResult.Status -ne "Succeeded") {
        throw "Guest VM Run Command did not complete successfully. Status: $($runResult.Status)"
    }

    Write-Output "Run Command completed. Check the guest encryption status."
}
catch {
    Write-Error ("RUNBOOK_ERROR: " + $_.Exception.Message)
    throw
}
