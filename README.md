
Get-ChildItem -LiteralPath "C:\Users\vi_shreshtap1\AppData\Local" -Directory -Force | ForEach-Object { $f=$_; $s=(Get-ChildItem -LiteralPath $f.FullName -File -Recurse -Force -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum; [PSCustomObject]@{Folder=$f.Name; SizeGB=[math]::Round($s/1GB,2); Path=$f.FullName} } | Sort-Object SizeGB -Descending | Format-Table -AutoSize
