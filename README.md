
$Profiles = Get-CimInstance Win32_UserProfile |
    Where-Object {
        $_.Special -eq $false -and
        $_.LocalPath -like "C:\Users\*"
    }

$Empty = Join-Path $env:TEMP ("ConvexEmpty_" + [guid]::NewGuid())

New-Item -ItemType Directory -Path $Empty -Force | Out-Null

$Results = @()

foreach ($Profile in $Profiles) {

    $Target = Join-Path $Profile.LocalPath "Convex Dropbox"

    if (Test-Path -LiteralPath $Target) {

        Write-Host "Found: $Target" -ForegroundColor Yellow

        try {
            robocopy $Empty $Target /MIR /R:1 /W:1 /XJ /NP /NFL /NDL

            $RC = $LASTEXITCODE

            if ($RC -ge 8) {
                throw "Robocopy failed. Exit code: $RC"
            }

            Remove-Item -LiteralPath $Target -Force -ErrorAction Stop

            if (Test-Path -LiteralPath $Target) {
                throw "Folder still exists."
            }

            Write-Host "SUCCESS: $Target" -ForegroundColor Green

            $Results += [PSCustomObject]@{
                Username = Split-Path $Profile.LocalPath -Leaf
                Status   = "Deleted"
            }
        }
        catch {
            Write-Host "FAILED: $Target - $($_.Exception.Message)" -ForegroundColor Red

            $Results += [PSCustomObject]@{
                Username = Split-Path $Profile.LocalPath -Leaf
                Status   = "Failed"
            }
        }
    }
}

Remove-Item -LiteralPath $Empty -Force -ErrorAction SilentlyContinue

Write-Host "`n========== CLEANUP SUMMARY ==========" -ForegroundColor Cyan

$Results | Format-Table -AutoSize

if ($Results.Count -eq 0) {
    Write-Host "No Convex Dropbox folder found." -ForegroundColor Yellow
}
