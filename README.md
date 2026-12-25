$KeyFile = "C:\Temp\BitLocker-Recovery-$env:COMPUTERNAME.txt"

if (!(Test-Path $KeyFile)) {
    Write-Output "FAIL: Recovery file missing"
    return
}

$FileText = Get-Content -Raw -Path $KeyFile
$FileDigits = ($FileText -replace '[^0-9]', '')

$BdeOutput = (& "$env:windir\System32\manage-bde.exe" -protectors -get C: 2>&1 | Out-String)
$BdeDigits = ($BdeOutput -replace '[^0-9]', '')

$FileKey = [regex]::Matches($FileText, '(?<!\d)(?:\d{6}-){7}\d{6}(?!\d)')
$BdeKey = [regex]::Matches($BdeOutput, '(?<!\d)(?:\d{6}-){7}\d{6}(?!\d)')

$Match = $false

foreach ($F in $FileKey) {
    foreach ($B in $BdeKey) {
        if (($F.Value -replace '-', '') -eq ($B.Value -replace '-', '')) {
            $Match = $true
        }
    }
}

Write-Output "Recovery file exists: YES"
Write-Output "Recovery key matches active BitLocker protector: $Match"