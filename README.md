
Write-Host "Monitoring application disk writes for 60 seconds..." -ForegroundColor Yellow

$Before = @{}
Get-Process -ErrorAction SilentlyContinue | ForEach-Object {
    try {
        $Before[$_.Id] = [long]$_.IOWriteBytes
    } catch {}
}

Start-Sleep -Seconds 60

Get-Process -ErrorAction SilentlyContinue | ForEach-Object {
    try {
        $Old = $Before[$_.Id]
        $New = [long]$_.IOWriteBytes

        if ($null -ne $Old -and $New -gt $Old) {
            [PSCustomObject]@{
                Application = $_.ProcessName
                PID         = $_.Id
                Written_MB  = [math]::Round(($New-$Old)/1MB,2)
            }
        }
    } catch {}
} | Sort-Object Written_MB -Descending |
    Format-Table -AutoSize
