reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\SyncRootManager" /s | findstr /i "Dropbox"



reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\SyncRootManager" /s | findstr /i "Dropbox"