Get-AppxProvisionedPackage -Online |
Where-Object {$_.DisplayName -like "*Notepad*"} |
Select-Object DisplayName, Version, PackageName