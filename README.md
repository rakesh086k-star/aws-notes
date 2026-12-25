$KeyFile = "C:\Temp\BitLocker-Recovery-$env:COMPUTERNAME.txt"

if (Test-Path $KeyFile) {
    Get-Item $KeyFile | Select-Object FullName, Length, LastWriteTime
    Write-Output "Recovery key file exists."
}
else {
    Write-Output "Recovery key file NOT found."
}