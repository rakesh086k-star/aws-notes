$pkg = Get-AppxPackage -AllUsers -Name Microsoft.WindowsNotepad |
Where-Object { $_.Version -eq "11.2606.15.0" }

Remove-AppxPackage -Package $pkg.PackageFullName -AllUsers