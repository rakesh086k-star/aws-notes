$KeyFile = "C:\Temp\BitLocker-Recovery-$env:COMPUTERNAME.txt"

if (!(Test-Path $KeyFile)) {
    Write-Output "FAIL: Recovery file not found"
}
else {
    $Content = Get-Content $KeyFile
    $RecoveryFound = $false
    $ProtectorFound = $false

    foreach ($Line in $Content) {
        $CleanLine = $Line.Trim()

        if ($CleanLine -match '^RecoveryKey\s*:') {
            $RecoveryFound = $true
        }

        if ($CleanLine -match '^KeyProtectorId\s*:') {
            $ProtectorFound = $true
        }
    }

    Write-Output "Recovery file: Present"
    Write-Output "Recovery key entry: $RecoveryFound"
    Write-Output "Protector ID entry: $ProtectorFound"
}