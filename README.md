
$pkg = Get-AppxPackage Microsoft.WindowsNotepad |
       Sort-Object Version -Descending |
       Select-Object -First 1

if ($pkg) {
    Add-AppxPackage -DisableDevelopmentMode `
      -Register "$($pkg.InstallLocation)\AppxManifest.xml"
}
else {
    Write-Host "Notepad package not found for current user"
}



Get-WinEvent -LogName "Microsoft-Windows-AppXDeploymentServer/Operational" -MaxEvents 50 |
Where-Object {$_.LevelDisplayName -eq "Error"} |
Select-Object TimeCreated, Id, Message -First 10 |
Format-List
