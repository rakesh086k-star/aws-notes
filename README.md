Get-Process *Dropbox* -ErrorAction SilentlyContinue



$Target = "C:\Users\Anirudh342849\Convex Dropbox"

Test-Path -LiteralPath $Target



fsutil reparsepoint query "C:\Users\Anirudh342849\Convex Dropbox"