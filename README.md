
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

try {
    Write-Output "Connecting to Azure using Managed Identity..."

    Import-Module Az.Accounts -ErrorAction Stop
    Import-Module Az.Compute -ErrorAction Stop

    Connect-AzAccount -Identity -ErrorAction Stop | Out-Null

    Write-Output "Connected to Azure."
    Write-Output "Target VM: $VMName"
    Write-Output "Resource Group: $ResourceGroupName"

    # Validate target VM
    $vm = Get-AzVM -ResourceGroupName $ResourceGroupName `
                   -Name $VMName `
                   -ErrorAction Stop

    Write-Output "VM found. Preparing guest script..."

    # Script that runs inside the Windows VM
    $guestScript = @'
$ErrorActionPreference = "Stop"

try {
    Import-Module BitLocker -ErrorAction Stop

    $drive = $env:SystemDrive
    $recoveryFolder = "C:\Temp"

    Write-Output "Checking TPM..."

    $tpm = Get-Tpm

    if (-not $tpm.TpmPresent -or -not $tpm.TpmReady) {
        throw "TPM is not present or not ready."
    }

    Write-Output "TPM validation successful."

    $blv = Get-BitLockerVolume -MountPoint $drive

    # Do not create another recovery protector if one already exists
    $recovery = $blv.KeyProtector |
        Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword"
        } |
        Select-Object -First 1

    if (-not $recovery) {
        Write-Output "Creating Recovery Password protector..."

        Add-BitLockerKeyProtector `
            -MountPoint $drive `
            -RecoveryPasswordProtector `
            -ErrorAction Stop | Out-Null
    }
    else {
        Write-Output "Existing Recovery Password protector found."
    }

    # Re-read the volume to retrieve the recovery password
    $blv = Get-BitLockerVolume -MountPoint $drive

    $recovery = $blv.KeyProtector |
        Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword"
        } |
        Select-Object -First 1

    if (-not $recovery -or
        [string]::IsNullOrWhiteSpace($recovery.RecoveryPassword)) {
        throw "Recovery Password could not be retrieved. Encryption not started."
    }

    # Save recovery information locally
    New-Item -Path $recoveryFolder `
             -ItemType Directory `
             -Force | Out-Null

    $recoveryFile = Join-Path $recoveryFolder `
        "BitLocker-Recovery-$env:COMPUTERNAME.txt"

    @"
Computer: $env:COMPUTERNAME
Recovery Key ID: $($recovery.KeyProtectorId)
Recovery Password: $($recovery.RecoveryPassword)
Created: $(Get-Date)
"@ | Set-Content -Path $recoveryFile -Force -ErrorAction Stop

    # Restrict file access to SYSTEM and local Administrators
    & icacls.exe $recoveryFile /inheritance:r `
        /grant:r "*S-1-5-18:(F)" "*S-1-5-32-544:(F)" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Could not set recovery file permissions."
    }

    if (-not (Test-Path $recoveryFile) -or
        (Get-Item $recoveryFile).Length -eq 0) {
        throw "Recovery file was not saved correctly."
    }

    Write-Output "Recovery file saved securely in C:\Temp."

    # Ensure TPM protector exists without creating duplicates
    $blv = Get-BitLockerVolume -MountPoint $drive

    $tpmProtector = $blv.KeyProtector |
        Where-Object {
            $_.KeyProtectorType -eq "Tpm"
        } |
        Select-Object -First 1

    if (-not $tpmProtector) {
        Write-Output "Adding TPM protector..."

        Add-BitLockerKeyProtector `
            -MountPoint $drive `
            -TpmProtector `
            -ErrorAction Stop | Out-Null
    }
    else {
        Write-Output "Existing TPM protector found."
    }

    # Refresh volume status before starting encryption
    $blv = Get-BitLockerVolume -MountPoint $drive

    if ($blv.VolumeStatus -eq "FullyDecrypted") {

        Write-Output "Starting FULL volume encryption..."

        # No UsedSpaceOnly option: full-volume encryption
        & manage-bde.exe -on $drive -em XtsAes256

        if ($LASTEXITCODE -ne 0) {
            throw "manage-bde encryption command failed. Exit code: $LASTEXITCODE"
        }
    }
    elseif ($blv.VolumeStatus -eq "EncryptionInProgress") {
        Write-Output "Encryption is already in progress. No new operation started."
    }
    elseif ($blv.VolumeStatus -eq "FullyEncrypted") {

        if ($blv.ProtectionStatus -ne "On") {
            Write-Output "Enabling BitLocker protection..."

            & manage-bde.exe -protectors -enable $drive

            if ($LASTEXITCODE -ne 0) {
                throw "Could not enable BitLocker protection."
            }
        }
        else {
            Write-Output "Drive is already fully encrypted and protected."
        }
    }
    else {
        throw "Unexpected BitLocker volume status: $($blv.VolumeStatus)"
    }

    # Return status only; never return the Recovery Password
    $finalStatus = Get-BitLockerVolume -MountPoint $drive

    Write-Output "BITLOCKER_OPERATION_SUBMITTED"
    Write-Output "Volume Status: $($finalStatus.VolumeStatus)"
    Write-Output "Encryption Percentage: $($finalStatus.EncryptionPercentage)"
    Write-Output "Protection Status: $($finalStatus.ProtectionStatus)"
    Write-Output "Encryption Method: $($finalStatus.EncryptionMethod)"
    Write-Output "Recovery file path: $recoveryFile"
}
catch {
    Write-Output "GUEST_ERROR: $($_.Exception.Message)"
    exit 1
}
'@

    # Save guest script temporarily on the Automation worker
    $scriptPath = Join-Path $env:TEMP "AVD-BitLocker-Guest.ps1"

    Set-Content -Path $scriptPath `
                -Value $guestScript `
                -Encoding UTF8 `
                -Force

    Write-Output "Starting BitLocker operation inside guest VM..."

    try {
        $result = Invoke-AzVMRunCommand `
            -ResourceGroupName $ResourceGroupName `
            -Name $VMName `
            -CommandId "RunPowerShellScript" `
            -ScriptPath $scriptPath `
            -ErrorAction Stop

        $messages = @(
            $result.Value | ForEach-Object { $_.Message }
        )

        $guestOutput = $messages -join "`n"

        if ($guestOutput -match "GUEST_ERROR:") {
            throw $guestOutput
        }

        Write-Output $guestOutput
        Write-Output "Azure Run Command completed."
    }
    finally {
        if (Test-Path $scriptPath) {
            Remove-Item $scriptPath -Force
        }
    }
}
catch {
    Write-Error "RUNBOOK FAILED: $($_.Exception.Message)"
    throw
}
