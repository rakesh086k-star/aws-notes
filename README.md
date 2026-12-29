
$Target = "C:\Users\Anirudh342849\Convex Dropbox"

try {
    # Verify exact target
    if (-not (Test-Path -LiteralPath $Target)) {
        throw "Target folder not found."
    }

    $Item = Get-Item -LiteralPath $Target -Force

    if (-not $Item.PSIsContainer) {
        throw "Target is not a directory."
    }

    if (($Item.Attributes -band [IO.FileAttributes]::ReparsePoint) -eq 0) {
        throw "Expected Reparse Point not found. Stopping."
    }

    Write-Host "Target verified: $Target" -ForegroundColor Yellow

    $Confirm = Read-Host "Type DELETE to remove this complete local folder"

    if ($Confirm -cne "DELETE") {
        throw "Operation cancelled."
    }

    # Remove the Cloud Files reparse point from this exact directory
    & fsutil.exe reparsepoint delete $Target

    if ($LASTEXITCODE -ne 0) {
        throw "Reparse point removal failed. Exit code: $LASTEXITCODE"
    }

    Write-Host "Reparse Point removed." -ForegroundColor Green

    # Delete only this local folder and its contents
    Remove-Item -LiteralPath $Target -Recurse -Force -ErrorAction Stop

    if (Test-Path -LiteralPath $Target) {
        throw "Folder still exists."
    }

    Write-Host "SUCCESS: Convex Dropbox completely deleted from this machine." -ForegroundColor Green
}
catch {
    Write-Host "FAILED: $($_.Exception.Message)" -ForegroundColor Red
}
