
$RootPath = "C:\Users\vi_shreshtp\AppData\Local"

if (!(Test-Path -LiteralPath $RootPath)) {
    Write-Host "Path not found. Available user profiles:" -ForegroundColor Red
    Get-ChildItem "C:\Users" -Directory | Select-Object FullName
}
else {
    Write-Host "Scanning all folders. Please wait..." -ForegroundColor Yellow

    $Results = Get-ChildItem -LiteralPath $RootPath -Directory -Force |
    ForEach-Object {
        $Folder = $_
        $Size = (Get-ChildItem -LiteralPath $Folder.FullName -File -Recurse -Force -ErrorAction SilentlyContinue |
            Measure-Object -Property Length -Sum).Sum

        [PSCustomObject]@{
            Folder = $Folder.Name
            SizeGB = [math]::Round(($Size / 1GB), 2)
            SizeMB = [math]::Round(($Size / 1MB), 2)
            Path = $Folder.FullName
        }
    }

    $Results | Sort-Object SizeGB -Descending | Format-Table -AutoSize
}
