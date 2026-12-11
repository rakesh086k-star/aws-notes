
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
                     -Name $VMName `
                     -ErrorAction Stop

    Write-Output "Target VM verified: $VMName"

    $GuestScript = @'
$ErrorActionPreference = "Stop"

try {
    Import-Module BitLocker -ErrorAction Stop

    $Drive = "C:"
    $Folder = "C:\Temp"
    $RecoveryFile = Join-Path $Folder "BitLocker-Recovery-$env:COMPUTERNAME.txt"

    # STEP 1 - Check TPM
    $Tpm = Get-Tpm -ErrorAction Stop

    if (-not $Tpm.TpmPresent -or -not $Tpm.TpmReady) {
        throw "TPM is not ready."
    }

    Write-Output "TPM validation successful."

    # STEP 2 - Read current BitLocker state
    $Volume = Get-BitLockerVolume -MountPoint $Drive -ErrorAction Stop

    # STEP 3 - Reuse existing Recovery Password protector
    $Recovery = $Volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    if (-not $Recovery) {
        Write-Output "Creating Recovery Password protector once..."

        $Added = Add-BitLockerKeyProtector `
            -MountPoint $Drive `
            -RecoveryPasswordProtector `
            -ErrorAction Stop

        $Recovery = $Added.KeyProtector |
            Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
            Select-Object -First 1
    }
    else {
        Write-Output "Existing Recovery Password protector found."
    }

    # STEP 4 - Get password from the returned protector object
    if (-not $Recovery -or
        [string]::IsNullOrWhiteSpace([string]$Recovery.RecoveryPassword)) {
        throw "Recovery password value was not returned by the BitLocker protector operation. No encryption started."
    }

    $RecoveryPassword = [string]$Recovery.RecoveryPassword

    if ($RecoveryPassword -notmatch '^\d{48}$') {
        throw "Recovery password format is invalid. No encryption started."
    }

    # STEP 5 - Check TPM protector
    $Volume = Get-BitLockerVolume -MountPoint $Drive -ErrorAction Stop

    $TpmProtector = $Volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "Tpm" } |
        Select-Object -First 1

    if (-not $TpmProtector) {
        Add-BitLockerKeyProtector `
            -MountPoint $Drive `
            -TpmProtector `
            -ErrorAction Stop | Out-Null
    }

    # STEP 6 - Save Recovery Password locally
    New-Item -Path $Folder -ItemType Directory -Force | Out-Null

    $Content = @"
Computer: $env:COMPUTERNAME
Drive: C:
Protector ID: $($Recovery.KeyProtectorId)
Recovery Password: $RecoveryPassword
Created: $(Get-Date)
"@

    Set-Content -LiteralPath $RecoveryFile `
        -Value $Content `
        -Encoding UTF8 `
        -Force `
        -ErrorAction Stop

    & icacls.exe $RecoveryFile /inheritance:r `
        /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Recovery file permissions could not be secured."
    }

    if (-not (Test-Path $RecoveryFile) -or
        (Get-Item $RecoveryFile).Length -eq 0) {
        throw "Recovery file verification failed."
    }

    Write-Output "Recovery file saved in C:\Temp. Password is not displayed."

    # STEP 7 - Start FULL volume encryption
    $Volume = Get-BitLockerVolume -MountPoint $Drive -ErrorAction Stop

    if ($Volume.VolumeStatus -eq "FullyDecrypted") {

        Write-Output "Starting full volume encryption using XTS-AES 256..."

        $ManageBde = "$env:SystemRoot\System32\manage-bde.exe"

        $Output = & $ManageBde -on C: -em xts_aes256 -skiphardwaretest 2>&1

        $ExitCode = $LASTEXITCODE

        if ($ExitCode -ne 0) {
            throw "manage-bde encryption failed. Exit code: $ExitCode. Details: $($Output -join ' ')"
        }

        Write-Output "Full-volume encryption command accepted."
    }
    elseif ($Volume.VolumeStatus -eq "EncryptionInProgress") {
        Write-Output "Encryption already in progress. No duplicate operation started."
    }
    elseif ($Volume.VolumeStatus -eq "EncryptionPaused") {
        Resume-BitLocker -MountPoint $Drive -ErrorAction Stop | Out-Null
        Write-Output "Paused encryption resumed."
    }
    elseif ($Volume.VolumeStatus -eq "FullyEncrypted") {
        Write-Output "Drive is already fully encrypted."
    }
    else {
        throw "Unexpected volume status: $($Volume.VolumeStatus)"
    }

    # STEP 8 - Return status only
    $Final = Get-BitLockerVolume -MountPoint $Drive -ErrorAction Stop

    Write-Output "----- BITLOCKER RESULT -----"
    Write-Output "Computer: $env:COMPUTERNAME"
    Write-Output "Volume Status: $($Final.VolumeStatus)"
    Write-Output "Encryption Percentage: $($Final.EncryptionPercentage)"
    Write-Output "Encryption Method: $($Final.EncryptionMethod)"
    Write-Output "Protection Status: $($Final.ProtectionStatus)"
    Write-Output "Recovery file: $RecoveryFile"

    if ($Final.VolumeStatus -eq "FullyEncrypted" -and
        $Final.ProtectionStatus -eq "On") {
        Write-Output "SUCCESS: Fully encrypted and protection is ON."
    }
    else {
        Write-Output "ENCRYPTION STARTED OR IN PROGRESS. Final completion is pending."
    }
}
catch {
    Write-Output "GUEST_ERROR: $($_.Exception.Message)"
    throw
}
'@

    $ScriptPath = Join-Path $env:TEMP "AVD-BitLocker-Final.ps1"

    Set-Content -LiteralPath $ScriptPath `
        -Value $GuestScript `
        -Encoding UTF8 `
        -Force

    try {
        Write-Output "Executing BitLocker script inside VM..."

        $Result = Invoke-AzVMRunCommand `
            -ResourceGroupName $ResourceGroupName `
            -VMName $VMName `
            -CommandId "RunPowerShellScript" `
            -ScriptPath $ScriptPath `
            -ErrorAction Stop

        foreach ($Entry in $Result.Value) {
            if ($Entry.Message) {
                Write-Output $Entry.Message

                if ($Entry.Message -match "GUEST_ERROR:") {
                    throw "Guest VM reported an error. Review the guest output."
                }
            }
        }

        Write-Output "Azure VM Run Command completed."
    }
    finally {
        Remove-Item -LiteralPath $ScriptPath -Force -ErrorAction SilentlyContinue
    }
}
catch {
    Write-Error "RUNBOOK FAILED: $($_.Exception.Message)"
    throw
}
