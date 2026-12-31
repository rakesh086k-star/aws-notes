Get-AppxPackage -AllUsers -Name Microsoft.WindowsNotepad |
ForEach-Object {
    Remove-AppxPackage -Package $_.PackageFullName -AllUsers
}