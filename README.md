$KeyFile = "C:\Temp\BitLocker-Recovery-$env:COMPUTERNAME.txt"
Get-Content $KeyFile | ForEach-Object {
    if ($_ -match '^RecoveryKey:') {
        "Recovery key entry: Present"
    }
    elseif ($_ -match '^KeyProtectorId:') {
        "Protector ID entry: Present"
    }
    else {
        "Other metadata entry: Present"
    }
}