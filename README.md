$FolderName = "Convex Dropbox"

Get-ChildItem -Path "C:\Users" -Directory -Force | ForEach-Object {

    $Target = Join-Path $_.FullName $FolderName

    if (Test-Path -LiteralPath $Target) {

        Write-Host "Deleting: $Target" -ForegroundColor Yellow

        takeown.exe /F $Target /R /D Y

        icacls.exe $Target /grant '*S-1-5-32-544:(OI)(CI)F' /T /C

        Remove-Item -LiteralPath $Target -Recurse -Force -ErrorAction Stop

        Write-Host "Successfully Deleted: $Target" -ForegroundColor Green
    }
}