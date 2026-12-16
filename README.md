
Write-Host "===== MACHINE INACTIVITY ====="
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v InactivityTimeoutSecs

Write-Host "`n===== USER SCREEN SAVER POLICY ====="
reg query "HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop"

Write-Host "`n===== USER DESKTOP SETTINGS ====="
reg query "HKCU\Control Panel\Desktop" /v ScreenSaveActive
reg query "HKCU\Control Panel\Desktop" /v ScreenSaveTimeOut
reg query "HKCU\Control Panel\Desktop" /v ScreenSaverIsSecure

Write-Host "`n===== RDP SESSION TIME LIMIT ====="
reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services" /v MaxIdleTime
