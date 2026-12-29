$Target = "C:\Users\Anirudh342849\Convex Dropbox"

if (-not (Test-Path -LiteralPath $Target)) {
    Write-Host "Folder already deleted." -ForegroundColor Yellow
    return
}

$Empty = Join-Path $env:TEMP ("Empty_" + [guid]::NewGuid())

New-Item -ItemType Directory -Path $Empty -Force | Out-Null

Write-Host "Deleting Convex Dropbox contents..." -ForegroundColor Yellow

robocopy $Empty $Target /MIR /R:1 /W:1 /XJ /NP

$RC = $LASTEXITCODE

if ($RC -ge 8) {
    Write-Host "Deletion incomplete. Robocopy code: $RC" -ForegroundColor Red
}
else {
    Remove-Item -LiteralPath $Target -Recurse -Force -ErrorAction Stop

    if (Test-Path -LiteralPath $Target) {
        Write-Host "Folder still exists." -ForegroundColor Red
    }
    else {
        Write-Host "SUCCESS: Convex Dropbox deleted from this machine." -ForegroundColor Green
    }
}

Remove-Item -LiteralPath $Empty -Force -ErrorAction SilentlyContinue