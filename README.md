cmd /c assoc .txt


cmd /c ftype txtfile



Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.txt\UserChoice" -ErrorAction SilentlyContinue | Format-List ProgId,Hash

