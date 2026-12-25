
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

Write-Output "Connecting to Azure Managed Identity..."
Connect-AzAccount -Identity | Out-Null
Write-Output "Azure authentication successful."

$GuestScript = @'
$ErrorActionPreference = "Stop"

try {
    Import-Module BitLocker -ErrorAction Stop

    $Drive = "C:"
    $Folder = "C:\Temp"
    $KeyFile = Join-Path $Folder ("BitLocker-Recovery-" + $env:COMPUTERNAME + ".txt")

    Write-Output "Checking TPM..."
    $Tpm = Get-Tpm

    if (-not $Tpm.TpmPresent -or -not $Tpm.TpmReady) {
        throw "TPM is not present or ready."
    }

    if (-not (Test-Path $Folder)) {
        New-Item -Path $Folder -ItemType Directory -Force | Out-Null
    }

    # Read effective BitLocker policy.
    $PolicyPath = "HKLM:\SOFTWARE\Policies\Microsoft\FVE"
    $Policy = $null

    if (Test-Path $PolicyPath) {
        $Policy = Get-ItemProperty -Path $PolicyPath
    }

    $XtsPolicy = $null
    $LegacyPolicy = $null

    if ($Policy) {
        $XtsPolicy = $Policy.EncryptionMethodWithXtsOs
        $LegacyPolicy = $Policy.EncryptionMethod
    }

    Write-Output "Checking OS encryption policy..."

    if ($null -ne $XtsPolicy) {
        Write-Output "EncryptionMethodWithXtsOs = $XtsPolicy"

        if ([int]$XtsPolicy -ne 7) {
            throw "OS BitLocker policy is not XTS-AES 256. Set EncryptionMethodWithXtsOs to 7 through the authorized policy owner."
        }
    }
    elseif ($null -ne $LegacyPolicy) {
        throw "Legacy EncryptionMethod policy is configured as $LegacyPolicy, but EncryptionMethodWithXtsOs is not configured. Resolve the OS drive policy to XTS-AES 256 (7) before encryption."
    }
    else {
        Write-Output "No explicit OS encryption method policy found. Requesting XTS-AES 256."
    }

    # Check current volume.
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    if ($Volume.VolumeStatus -ne "FullyDecrypted" -and
        $Volume.VolumeStatus -ne "EncryptionInProgress" -and
        $Volume.VolumeStatus -ne "FullyEncrypted") {
        throw "Unexpected volume state: $($Volume.VolumeStatus)"
    }

    # Ensure Recovery Password protector exists.
    $Recovery = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    if (-not $Recovery) {
        Write-Output "Adding Recovery Password protector..."
        Add-BitLockerKeyProtector `
            -MountPoint $Drive `
            -RecoveryPasswordProtector `
            -ErrorAction Stop | Out-Null
    }
    else {
        Write-Output "Existing Recovery Password protector found."
    }

    # Ensure TPM protector exists.
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    $TpmProtector = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "Tpm" } |
        Select-Object -First 1

    if (-not $TpmProtector) {
        Write-Output "Adding TPM protector..."
        Add-BitLockerKeyProtector `
            -MountPoint $Drive `
            -TpmProtector `
            -ErrorAction Stop | Out-Null
    }
    else {
        Write-Output "Existing TPM protector found. No duplicate will be added."
    }

    # Retrieve Recovery Password.
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    $Recovery = @($Volume.KeyProtector) |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    if (-not $Recovery) {
        throw "Recovery Password protector is missing."
    }

    $BdeOutput = (& manage-bde.exe -protectors -get $Drive 2>&1 | Out-String)

    $PasswordMatch = [regex]::Match(
        $BdeOutput,
        '(?<!\d)(?:\d{6}-){7}\d{6}(?!\d)'
    )

    if (-not $PasswordMatch.Success) {
        throw "Could not retrieve the Recovery Password."
    }

    $RecoveryPassword = $PasswordMatch.Value
    $RecoveryId = $Recovery.KeyProtectorId

    # Save recovery details locally.
    @(
        "ComputerName: $env:COMPUTERNAME"
        "Drive: $Drive"
        "KeyProtectorId: $RecoveryId"
        "RecoveryPassword: $RecoveryPassword"
        "CreatedUTC: $((Get-Date).ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss'))"
    ) | Set-Content -Path $KeyFile -Encoding ASCII -Force

    & icacls.exe $KeyFile /inheritance:r /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Could not restrict recovery file permissions."
    }

    Write-Output "Recovery key file saved: $KeyFile"

    # Start or resume full-volume XTS-AES 256 encryption.
    $Volume = Get-BitLockerVolume -MountPoint $Drive

    if ($Volume.VolumeStatus -eq "FullyDecrypted") {
        Write-Output "Starting full-volume XTS-AES 256 encryption..."

        $WmiVolume = Get-CimInstance `
            -Namespace "root\CIMV2\Security\MicrosoftVolumeEncryption" `
            -ClassName Win32_EncryptableVolume `
            -Filter "DriveLetter='C:'" `
            -ErrorAction Stop

        if (-not $WmiVolume) {
            throw "BitLocker WMI volume instance not found."
        }

        $EncryptResult = Invoke-CimMethod `
            -InputObject $WmiVolume `
            -MethodName Encrypt `
            -Arguments @{
                EncryptionMethod = [uint32]7
                EncryptionFlags = [uint32]0
            } `
            -ErrorAction Stop

        if ([uint32]$EncryptResult.ReturnValue -ne 0) {
            $Code = [uint32]$EncryptResult.ReturnValue
            $HexCode = "0x{0:X8}" -f $Code
            throw "WMI encryption failed. ReturnValue=$Code ($HexCode)"
        }

        Write-Output "Encryption request accepted."
    }
    else {
        Write-Output "Drive is already encrypted or encryption is in progress."
    }

    $Final = Get-BitLockerVolume -MountPoint $Drive

    Write-Output "Final BitLocker status:"
    Write-Output "Volume Status: $($Final.VolumeStatus)"
    Write-Output "Encryption Method: $($Final.EncryptionMethod)"
    Write-Output "Encryption Percentage: $($Final.EncryptionPercentage)"
    Write-Output "Protection Status: $($Final.ProtectionStatus)"
    Write-Output "Recovery file: $KeyFile"

    Write-Output "BITLOCKER_RESULT=SUCCESS"
}
catch {
    Write-Output "BITLOCKER_RESULT=FAILED"
    Write-Output ("ERROR: " + $_.Exception.Message)
    Write-Output ("ERROR TYPE: " + $_.Exception.GetType().FullName)
    Write-Output ("STACK: " + $_.ScriptStackTrace)
    exit 1
}
'@

Write-Output "Starting BitLocker operation on $VMName"

$Result = Invoke-AzVMRunCommand `
    -ResourceGroupName $ResourceGroupName `
    -VMName $VMName `
    -CommandId "RunPowerShellScript" `
    -ScriptString $GuestScript `
    -ErrorAction Stop

$Messages = @($Result.Value | ForEach-Object { $_.Message })

foreach ($Message in $Messages) {
    if ($Message) {
        Write-Output $Message
    }
}

$Failed = $Messages | Where-Object {
    $_ -match "BITLOCKER_RESULT=FAILED"
}

$Succeeded = $Messages | Where-Object {
    $_ -match "BITLOCKER_RESULT=SUCCESS"
}

if ($Failed -or -not $Succeeded) {
    throw "BitLocker operation failed. Check guest output."
}

Write-Output "Runbook completed successfully."
