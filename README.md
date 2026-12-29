$P = "C:\Users\Anirudh342849\Convex Dropbox"

$Item = Get-Item -LiteralPath $P -Force

Write-Host "Folder: $($Item.FullName)"
Write-Host "Attributes: $($Item.Attributes)"
Write-Host "Attribute Hex: $([Convert]::ToString([int]$Item.Attributes,16))"
Write-Host "Is Reparse Point: $(($Item.Attributes -band [IO.FileAttributes]::ReparsePoint) -ne 0)"

fsutil reparsepoint query "$P"