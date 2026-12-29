
param(
    [switch]$Execute
)

# =====================================================
# Convex Dropbox Cleanup Script
# Scope: C:\Users\<Username>\Convex Dropbox
# Default Mode: Dry Run
# Actual Deletion: -Execute
# =====================================================

$ErrorActionPreference = "Stop"

$UsersRoot = "C:\Users"
$FolderName = "Convex Dropbox"

$TimeStamp = Get-Date -Format "yyyyMMdd_HHmmss"
$LogRoot = "C:\ProgramData\ConvexCleanup"

New-Item -Path $LogRoot -ItemType Directory -Force | Out-Null

$LogFile = Join-Path $LogRoot "Cleanup_$TimeStamp.log"
$ReportFile = Join-Path $LogRoot "Report_$TimeStamp.csv"

# Check Administrator Rights
$Identity = [Security.Principal.WindowsIdentity]::GetCurrent()
$Principal = New-Object Security.Principal.WindowsPrincipal($Identity)

if (-not $Principal.IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator
)) {
    Write-Host "Please run PowerShell as Administrator." -ForegroundColor Red
    exit 1
}

# Confirm Execution
if ($Execute) {
    Write-Host ""
    Write-Host "WARNING: Actual deletion mode enabled!" -ForegroundColor Red
    Write-Host "Target folder: $FolderName"
    $Confirm = Read-Host "Type DELETE to continue"

    if ($Confirm -cne "DELETE") {
        Write-Host "Operation cancelled." -ForegroundColor Yellow
        exit 0
    }
}
else {
    Write-Host "DRY RUN MODE - No files will be deleted." -ForegroundColor Cyan
}

# Create empty source for Robocopy
$EmptySource = Join-Path $LogRoot ("Empty_" + [guid]::NewGuid())

New-Item -Path $EmptySource -ItemType Directory -Force | Out-Null

$Results = @()

try {

    # Discover User Profiles dynamically
    $Profiles = Get-ChildItem -LiteralPath $UsersRoot -Directory -Force

    foreach ($Profile in $Profiles) {

        $Target = Join-Path $Profile.FullName $FolderName

        if (-not (Test-Path -LiteralPath $Target)) {
            continue
        }

        Write-Host ""
        Write-Host "Found: $Target" -ForegroundColor Yellow

        try {

            # Do not follow profile junctions or target reparse points
            $ProfileItem = Get-Item -LiteralPath $Profile.FullName -Force
            $TargetItem = Get-Item -LiteralPath $Target -Force

            if (($ProfileItem.Attributes -band [IO.FileAttributes]::ReparsePoint) -or
                ($TargetItem.Attributes -band [IO.FileAttributes]::ReparsePoint)) {

                throw "Profile or target is a reparse point. Skipping for safety."
            }

            if (-not $Execute) {

                # Dry Run - Preview only
                robocopy $EmptySource $Target /MIR /L /R:0 /W:0 /XJ /NP /TEE "/LOG+:$LogFile"

                $RC = $LASTEXITCODE

                if ($RC -ge 8) {
                    $Status = "DryRun_Error"
                }
                else {
                    $Status = "DryRun_Reviewed"
                }

            }
            else {

                # Take ownership
                & takeown.exe /F $Target /A /R /D Y 2>&1 |
                    Out-File -FilePath $LogFile -Append -Encoding utf8

                # Grant Local Administrators full control
                & icacls.exe $Target /grant '*S-1-5-32-544:(OI)(CI)F' /T /C /L 2>&1 |
                    Out-File -FilePath $LogFile -Append -Encoding utf8

                # Remove contents using Robocopy
                robocopy $EmptySource $Target /MIR /ZB /R:1 /W:1 /XJ /NP /TEE "/LOG+:$LogFile"

                $RC = $LASTEXITCODE

                if ($RC -lt 8) {

                    # Remove remaining empty root folder
                    Remove-Item -LiteralPath $Target -Force -ErrorAction Stop

                    if (-not (Test-Path -LiteralPath $Target)) {
                        $Status = "Success"
                    }
                    else {
                        $Status = "Failed_Verification"
                    }

                }
                else {
                    $Status = "Failed_Robocopy"
                }
            }

        }
        catch {
            $Status = "Failed"
            $_.Exception.Message | Out-File -FilePath $LogFile -Append -Encoding utf8
        }

        Write-Host "$Profile : $Status" -ForegroundColor Cyan

        $Results += [PSCustomObject]@{
            ComputerName = $env:COMPUTERNAME
            Username     = $Profile.Name
            TargetPath   = $Target
            Status       = $Status
            RobocopyCode = $RC
            Time         = Get-Date
        }
    }

}
finally {

    # Remove temporary empty source
    Remove-Item -LiteralPath $EmptySource -Force -ErrorAction SilentlyContinue

    # Generate CSV Report
    $Results | Export-Csv -Path $ReportFile -NoTypeInformation -Encoding UTF8
}

Write-Host ""
Write-Host "========== CLEANUP SUMMARY ==========" -ForegroundColor Green

$Results | Format-Table Username, Status, RobocopyCode -AutoSize

Write-Host "Log File: $LogFile"
Write-Host "Report File: $ReportFile"

Write-Host "=====================================" -ForegroundColor Green






cd C:\Temp

Set-ExecutionPolicy -Scope Process Bypass -Force

.\Remove-ConvexDropbox.ps1


.\Remove-ConvexDropbox.ps1 -Execute



