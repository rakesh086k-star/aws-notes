Get-AppxPackage -AllUsers -Name Microsoft.WindowsNotepad |
Format-List Name,Version,PackageFullName,Status,InstallLocation



Get-AppxProvisionedPackage -Online |
Where-Object {$_.DisplayName -like "*Notepad*"} |
Format-List DisplayName,Version,PackageName