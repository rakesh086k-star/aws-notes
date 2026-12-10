
param(
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName,

    [Parameter(Mandatory = $true)]
    [string]$VMName
)

$ErrorActionPreference = "Stop"

try {
    # Connect to Azure
    Import-Module Az.Accounts -ErrorAction Stop
    Import-Module Az.Compute -ErrorAction Stop

    Connect-AzAccount -Identity -ErrorAction Stop | Out-Null

    # Script to execute inside target VM
    $GuestScript = @'
$ErrorActionPreference = "Stop"

try {
    # 1. Validate TPM
    $TPM = Get-Tpm

    if (-not $TPM.TpmPresent -or -not $TPM.TpmReady) {
        throw "TPM is not ready."
    }

    # 2. Read current BitLocker status
    $Volume = Get-BitLockerVolume -MountPoint "C:" -ErrorAction Stop
    $CurrentStatus = [string]$Volume.VolumeStatus

    # 3. Check existing Recovery Password protector
    $RecoveryProtector = $Volume.KeyProtector |
        Where-Object {
            $_.KeyProtectorType -eq "RecoveryPassword"
        } |
        Select-Object -First 1

    # 4. Check existing TPM protector
    $TPMProtector = $Volume.KeyProtector |
        Where-Object {
            $_.KeyProtectorType -eq "Tpm"
        } |
        Select-Object -First 1

    if (-not $TPMProtector) {
        throw "TPM protector missing. Stopping safely."
    }

    # 5. Add Recovery Password only if missing
    if (-not $RecoveryProtector) {
        Add-BitLockerKeyProtector `
            -MountPoint "C:" `
            -RecoveryPasswordProtector `
            -ErrorAction Stop | Out-Null

        $Volume = Get-BitLockerVolume -MountPoint "C:"

        $RecoveryProtector = $Volume.KeyProtector |
            Where-Object {
                $_.KeyProtectorType -eq "RecoveryPassword"
            } |
            Select-Object -First 1
    }

    if (-not $RecoveryProtector -or
        [string]::IsNullOrWhiteSpace($RecoveryProtector.RecoveryPassword)) {
        throw "Recovery Password protector unavailable."
    }

    # 6. Save recovery key locally
    $Folder = "C:\Temp"
    New-Item -Path $Folder -ItemType Directory -Force | Out-Null

    $KeyFile = Join-Path $Folder (
        "BitLocker-Recovery-{0}.txt" -f $env:COMPUTERNAME
    )

    $KeyContent = @"
ComputerName: $env:COMPUTERNAME
Drive: C:
Recovery Password: $($RecoveryProtector.RecoveryPassword)
Protector ID: $($RecoveryProtector.KeyProtectorId)
Generated UTC: $([DateTime]::UtcNow.ToString("yyyy-MM-dd HH:mm:ss"))
"@

    Set-Content -Path $KeyFile -Value $KeyContent -Encoding UTF8 -Force

    # 7. Secure recovery file permissions
    & icacls.exe $KeyFile /inheritance:r /grant:r `
        "*S-1-5-18:F" "*S-1-5-32-544:F" | Out-Null

    if ($LASTEXITCODE -ne 0) {
        throw "Could not secure Recovery Key file."
    }

    if (-not (Test-Path $KeyFile) -or
        (Get-Item $KeyFile).Length -eq 0) {
        throw "Recovery Key file verification failed."
    }

    # 8. Start encryption only if fully decrypted
    if ($CurrentStatus -eq "FullyDecrypted") {

        $ManageBde = "$env:SystemRoot\System32\manage-bde.exe"

        $CommandOutput = & $ManageBde `
            -on C: `
            -usedspaceonly `
            -skiphardwaretest 2>&1 | Out-String

        $BdeExitCode = $LASTEXITCODE

        # 9. Verify actual volume status
        Start-Sleep -Seconds 5

        $FinalVolume = Get-BitLockerVolume -MountPoint "C:"
        $FinalStatus = [string]$FinalVolume.VolumeStatus

        if ($FinalStatus -notin @(
            "EncryptionInProgress",
            "FullyEncrypted"
        )) {
            throw "Encryption did not start. Exit code: $BdeExitCode. Details: $CommandOutput"
        }

        $Message = "Encryption started. Exit code: $BdeExitCode"
    }
    elseif ($CurrentStatus -eq "EncryptionInProgress") {
        $FinalVolume = $Volume
        $Message = "Encryption already in progress."
    }
    elseif ($CurrentStatus -eq "FullyEncrypted") {
        $FinalVolume = $Volume
        $Message = "Drive already fully encrypted."
    }
    else {
        throw "Unexpected volume status: $CurrentStatus"
    }

    # 10. Return status only - never return Recovery Password
    $Result = [PSCustomObject]@{
        Status               = "Success"
        ComputerName         = $env:COMPUTERNAME
        VolumeStatus         = [string]$FinalVolume.VolumeStatus
        ProtectionStatus     = [string]$FinalVolume.ProtectionStatus
        EncryptionPercentage = $FinalVolume.EncryptionPercentage
        RecoveryFileCreated  = (Test-Path $KeyFile)
        Message              = $Message
    }

    Write-Output ("RESULT_JSON=" + ($Result | ConvertTo-Json -Compress))
}
catch {
    $Result = [PSCustomObject]@{
        Status       = "Failed"
        ComputerName = $env:COMPUTERNAME
        Error        = $_.Exception.Message
    }

    Write-Output ("RESULT_JSON=" + ($Result | ConvertTo-Json -Compress))
    exit 1
}
'@

    # 11. Execute inside Azure VM
    $RunResult = Invoke-AzVMRunCommand `
        -ResourceGroupName $ResourceGroupName `
        -VMName $VMName `
        -CommandId "RunPowerShellScript" `
        -ScriptString $GuestScript `
        -ErrorAction Stop

    # 12. Validate guest result
    $FoundResult = $false

    foreach ($Entry in $RunResult.Value) {
        $MessageText = [string]$Entry.Message

        $Match = [regex]::Match(
            $MessageText,
            'RESULT_JSON=(\{[^\r\n]*\})'
        )

        if ($Match.Success) {
            $FoundResult = $true

            $GuestResult = $Match.Groups[1].Value |
                ConvertFrom-Json

            if ($GuestResult.Status -ne "Success") {
                throw ("Guest VM failed: " + $GuestResult.Error)
            }

            Write-Output ($GuestResult | ConvertTo-Json -Compress)
        }
    }

    if (-not $FoundResult) {
        throw "No valid guest result received. Check VM Agent and Run Command."
    }
}
catch {
    Write-Error ("Runbook failed: " + $_.Exception.Message)
    throw
}