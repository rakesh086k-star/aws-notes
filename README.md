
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
    Write-Output "Executing BitLocker validation..."

    $GuestScript = @'
$ErrorActionPreference = "Stop"

try {
    Import-Module BitLocker -ErrorAction Stop

    $Drive = "C:"
    $FileName = "BitLocker-Recovery-$env:COMPUTERNAME.txt"

    # Search the original and Windows TEMP locations.
    $Candidates = @(
        "C:\Temp\$FileName",
        "$env:windir\Temp\$FileName"
    )

    $KeyFile = $Candidates |
        Where-Object { Test-Path -LiteralPath $_ } |
        Select-Object -First 1

    if (-not $KeyFile) {
        throw "Recovery key file not found in C:\Temp or C:\Windows\Temp. No encryption started."
    }

    $KeyText = Get-Content -LiteralPath $KeyFile -Raw

    if ($KeyText -notmatch '(?im)^RecoveryKey:\s*([0-9-]+)') {
        throw "RecoveryKey entry not found in recovery file."
    }

    $KeyDigits = $Matches[1] -replace '\D',''

    if ($KeyDigits.Length -ne 48) {
        throw "Recovery key file does not contain a valid 48-digit key."
    }

    if ($KeyText -notmatch '(?im)^KeyProtectorId:\s*\{?([0-9a-f-]{36})\}?') {
        throw "KeyProtectorId not found in recovery file."
    }

    $FileProtectorId = $Matches[1].Trim('{}').ToLowerInvariant()

    # Validate TPM.
    $Tpm = Get-Tpm

    if (-not $Tpm.TpmPresent -or -not $Tpm.TpmReady) {
        throw "TPM is not present or not ready."
    }

    $Volume = Get-BitLockerVolume -MountPoint $Drive

    $Recovery = $Volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "RecoveryPassword" } |
        Select-Object -First 1

    if (-not $Recovery) {
        throw "Recovery Password protector is missing."
    }

    $CurrentProtectorId = ([string]$Recovery.KeyProtectorId).
        Trim('{}').ToLowerInvariant()

    if ($FileProtectorId -ne $CurrentProtectorId) {
        throw "Recovery file protector ID does not match the current protector."
    }

    $TpmProtector = $Volume.KeyProtector |
        Where-Object { $_.KeyProtectorType -eq "Tpm" } |
        Select-Object -First 1

    if (-not $TpmProtector) {
        throw "TPM protector is missing. No encryption started."
    }

    Write-Output "Recovery key file verified."
    Write-Output "Recovery Password protector verified."
    Write-Output "TPM protector verified."

    # Configure XTS-AES 256 for OS drive.
    $PolicyPath = "HKLM:\SOFTWARE\Policies\Microsoft\FVE"

    if (-not (Test-Path $PolicyPath)) {
        New-Item -Path $PolicyPath -Force | Out-Null
    }

    New-ItemProperty -Path $PolicyPath `
        -Name "EncryptionMethodWithXtsOs" `
        -PropertyType DWord `
        -Value 7 -Force | Out-Null

    $Policy = (Get-ItemProperty -Path $PolicyPath `
        -Name "EncryptionMethodWithXtsOs").EncryptionMethodWithXtsOs

    if ($Policy -ne 7) {
        throw "XTS-AES 256 policy verification failed."
    }

    $Volume = Get-BitLockerVolume -MountPoint $Drive
    $Status = [string]$Volume.VolumeStatus

    if ($Status -eq "FullyEncrypted") {
        if ([string]$Volume.EncryptionMethod -ne "XtsAes256") {
            throw "Drive is encrypted using a different encryption method."
        }

        $Message = "Drive is already fully encrypted with XTS-AES 256."
    }
    elseif ($Status -eq "FullyDecrypted") {

        # Windows BitLocker WMI: 7 = XTS-AES 256.
        # EncryptionFlags 0 = encrypt the complete volume.
        $WmiVolume = Get-CimInstance `
            -Namespace "root\CIMV2\Security\MicrosoftVolumeEncryption" `
            -ClassName "Win32_EncryptableVolume" |
            Where-Object { $_.DriveLetter -eq $Drive } |
            Select-Object -First 1

        if (-not $WmiVolume) {
            throw "BitLocker WMI volume not found."
        }

        Write-Output "Starting full C: drive encryption..."

        $Result = Invoke-CimMethod `
            -InputObject $WmiVolume `
            -MethodName "Encrypt" `
            -Arguments @{
                EncryptionMethod = [uint32]7
                EncryptionFlags  = [uint32]0
            } `
            -ErrorAction Stop

        if ($Result.ReturnValue -ne 0) {
            throw "BitLocker WMI encryption failed. Return code: $($Result.ReturnValue)"
        }

        $Message = "Full drive encryption request accepted."
    }
    else {
        throw "Drive is not fully decrypted. Current state: $Status. No new encryption request sent."
    }

    $Final = Get-BitLockerVolume -MountPoint $Drive

    [PSCustomObject]@{
        Status               = "Success"
        ComputerName         = $env:COMPUTERNAME
        RecoveryFile         = $KeyFile
        VolumeStatus         = [string]$Final.VolumeStatus
        EncryptionMethod     = [string]$Final.EncryptionMethod
        EncryptionPercentage = $Final.EncryptionPercentage
        ProtectionStatus     = [string]$Final.ProtectionStatus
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

    $RunResult = Invoke-AzVMRunCommand `
        -ResourceGroupName $ResourceGroupName `
        -VMName $VMName `
        -CommandId "RunPowerShellScript" `
        -ScriptString $GuestScript `
        -ErrorAction Stop

    $Messages = @($RunResult.Value | ForEach-Object { $_.Message })

    foreach ($Message in $Messages) {
        Write-Output $Message
    }

    $CombinedOutput = $Messages -join "`n"

    if ($CombinedOutput -match '"Status"\s*:\s*"Failed"') {
        throw "Guest VM reported a BitLocker failure. Review the guest output above."
    }

    if ($CombinedOutput -notmatch '"Status"\s*:\s*"Success"') {
        throw "Guest VM did not return a confirmed success status."
    }

    Write-Output "BitLocker guest operation reported success."
}
catch {
    Write-Error ("RUNBOOK FAILED: " + $_.Exception.Message)
    throw
}
