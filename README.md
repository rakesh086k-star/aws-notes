$Target = "C:\Users\Isha262599\Convex Dropbox"

$Empty = Join-Path $env:TEMP ("Empty_" + [guid]::NewGuid())

New-Item -ItemType Directory -Path $Empty | Out-Null

# Delete contents using Robocopy
robocopy $Empty $Target /MIR /R:1 /W:1 /XJ

$Result = $LASTEXITCODE

if ($Result -lt 8) {

    Remove-Item -LiteralPath $Target -Force -ErrorAction Stop

    Write-Host "Convex Dropbox successfully deleted" -ForegroundColor Green

}
else {

    Write-Host "Deletion incomplete. Robocopy Exit Code: $Result" -ForegroundColor Red

}

Remove-Item -LiteralPath $Empty -Force -ErrorAction SilentlyContinue