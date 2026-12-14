& "$env:windir\System32\notepad.exe" "$env:USERPROFILE\Desktop\test.txt"

cmd /c assoc .txt

cmd /c ftype txtfile

Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.txt\UserChoice" -ErrorAction SilentlyContinue


Get-AppxPackage -AllUsers Microsoft.WindowsNotepad |
Format-List Name,Version,Status,PackageFullName