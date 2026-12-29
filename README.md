$P = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\SyncRootManager"

Get-ChildItem -LiteralPath $P -ErrorAction SilentlyContinue |
ForEach-Object {
    Write-Host "`n========== $($_.Name) ==========" -ForegroundColor Cyan
    Get-ItemProperty -LiteralPath $_.PSPath |
    Format-List *
}