Get-AppxPackage -AllUsers -Name Microsoft.WindowsNotepad |
Remove-AppxPackage -AllUsers

Get-AppxPackage -AllUsers -Name Microsoft.WindowsNotepad |
Remove-AppxPackage -AllUsers


winget install --exact --id 9MSMLRH6LZF3 --source msstore --accept-source-agreements --accept-package-agreements



Get-AppxPackage -AllUsers Microsoft.WindowsNotepad |
Select Name,Version,PackageFullName,Status