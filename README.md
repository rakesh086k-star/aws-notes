
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

try {
    Write-Output "Connecting to Azure Managed Identity..."

    Import-Module Az.Accounts -ErrorAction Stop
    Import-Module Az.Compute -ErrorAction Stop

    Connect-AzAccount -Identity -ErrorAction Stop | Out-Null

    $vm = Get-AzVM -ResourceGroupName $ResourceGroupName `
                   -Name $VMName `
                   -ErrorAction Stop

    Write-Output "Target VM verified: $($vm.Name)"
    Write-Output "Executing BitLocker validation and encryption..."

    $GuestScript = @'
$ErrorActionPreference = "Stop"

try {
    Import-Module BitLocker -ErrorAction Stop

    $MountPoint = "C:"
    $KeyFile = Join-Path $env:TEMP ("BitLocker-Recovery-{0}.txt" -f $env:COMPUTERNAME)

    # 1. Validate TPM
    $Tpm = Get-Tpm

    if (-not $Tpm.TpmPresent -or -not $Tpm.TpmReady) {
        throw "TPM is not present or not ready."
    }

    # 2. Read current BitLocker state
    $Volume = Get-BitLockerVolume -MountPoint $MountPoint

    # 3. Validate existing Recovery Password protector
    $RecoveryProtector = $Volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    if (-not $RecoveryProtector) {
        throw "Existing Recovery Password protector was not found. No encryption started."
    }

    # 4. Validate existing recovery key file.
    # Do not create another recovery protector or expose the key in job output.
    if (-not (Test-Path -LiteralPath $KeyFile)) {
        throw "Recovery key file not found at $KeyFile. No encryption started."
    }

    $KeyText = Get-Content -LiteralPath $KeyFile -Raw

    if ($KeyText -notmatch '(?im)^RecoveryKey:\s*([0-9-]+)') {
        throw "Recovery key entry is missing from the existing key file."
    }

    $KeyDigits = $Matches[1] -replace '\D', ''

    if ($KeyDigits.Length -ne 48) {
        throw "Recovery key file does not contain a valid 48-digit key."
    }

    if ($KeyText -notmatch '(?im)^KeyProtectorId:\s*\{?([0-9a-f-]{36})\}?') {
        throw "Recovery protector ID is missing from the key file."
    }

    $FileProtectorId = $Matches[1].ToLowerInvariant()
    $CurrentProtectorId = ([string]$RecoveryProtector.KeyProtectorId).
        Trim('{}').ToLowerInvariant()

    if ($FileProtectorId -ne $CurrentProtectorId) {
        throw "Recovery key file protector ID does not match the current BitLocker protector."
    }

    Write-Output "Existing recovery key file verified."
    Write-Output "Recovery Password protector verified."

    # 5. Check TPM protector. Add only if missing.
    $TpmProtector = $Volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "Tpm" } |
        Select-Object -First 1

    if (-not $TpmProtector) {
        Add-BitLockerKeyProtector -MountPoint $MountPoint `
                                  -TpmProtector `
                                  -ErrorAction Stop | Out-Null
    }

    Write-Output "TPM protector check completed."

    # 6. Configure XTS-AES 256 for the OS drive.
    # Value 7 = XTS-AES 256.
    $PolicyPath = "HKLM:\SOFTWARE\Policies\Microsoft\FVE"

    if (-not (Test-Path $PolicyPath)) {
        New-Item -Path $PolicyPath -Force | Out-Null
    }

    New-ItemProperty -Path $PolicyPath `
                     -Name "EncryptionMethodWithXtsOs" `
                     -PropertyType DWord `
                     -Value 7 `
                     -Force | Out-Null

    $PolicyValue = (Get-ItemProperty -Path $PolicyPath `
                    -Name "EncryptionMethodWithXtsOs").EncryptionMethodWithXtsOs

    if ($PolicyValue -ne 7) {
        throw "XTS-AES 256 OS encryption policy could not be verified."
    }

    # 7. Refresh BitLocker state.
    $Volume = Get-BitLockerVolume -MountPoint $MountPoint
    $Status = [string]$Volume.VolumeStatus
    $Method = [string]$Volume.EncryptionMethod

    Write-Output "Current volume status: $Status"

    if ($Status -eq "FullyEncrypted") {
        if ($Method -ne "XtsAes256") {
            throw "Drive is already encrypted with $Method, not XtsAes256. No change made."
        }

        $Message = "Drive is already fully encrypted with XTS-AES 256."
    }
    else {
        if ($Status -ne "FullyDecrypted" -and
            $Method -ne "XtsAes256") {
            throw "Encryption is already in progress or paused with method $Method. Stopped to avoid changing the encryption method."
        }

        # 8. Use the Windows BitLocker WMI method.
        # EncryptionMethod 7 = XTS-AES 256.
        # EncryptionFlags 0 = Full volume encryption (not Used Space Only).
        $WmiVolume = Get-CimInstance `
            -Namespace "root\CIMV2\Security\MicrosoftVolumeEncryption" `
            -ClassName "Win32_EncryptableVolume" |
            Where-Object { $_.DriveLetter -eq $MountPoint } |
            Select-Object -First 1

        if (-not $WmiVolume) {
            throw "Could not find the C: volume in the BitLocker WMI provider."
        }

        Write-Output "Starting full C: drive encryption with XTS-AES 256..."

        $WmiResult = Invoke-CimMethod `
            -InputObject $WmiVolume `
            -MethodName "Encrypt" `
            -Arguments @{
                EncryptionMethod = [uint32]7
                EncryptionFlags  = [uint32]0
            } `
            -ErrorAction Stop

        if ($WmiResult.ReturnValue -ne 0) {
            throw ("BitLocker WMI Encrypt failed. Return code: {0}" -f $WmiResult.ReturnValue)
        }

        $Message = "Full drive encryption command was accepted."
    }

    # 9. Return status only. Never return the recovery password.
    $FinalVolume = Get-BitLockerVolume -MountPoint $MountPoint

    [PSCustomObject]@{
        Status               = "Success"
        ComputerName         = $env:COMPUTERNAME
        Volume               = $MountPoint
        VolumeStatus         = [string]$FinalVolume.VolumeStatus
        EncryptionMethod     = [string]$FinalVolume.EncryptionMethod
        EncryptionPercentage = $FinalVolume.EncryptionPercentage
        ProtectionStatus     = [string]$FinalVolume.ProtectionStatus
        Message              = $Message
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

    $Result = Invoke-AzVMRunCommand `
        -ResourceGroupName $ResourceGroupName `
        -VMName $VMName `
        -CommandId "RunPowerShellScript" `
        -ScriptString $GuestScript `
        -ErrorAction Stop

    foreach ($Entry in $Result.Value) {
        if ($Entry.Message) {
            Write-Output $Entry.Message
        }
    }

    Write-Output "Guest VM command execution completed."
}
catch {
    Write-Error ("Runbook failed: " + $_.Exception.Message)
    throw
}
