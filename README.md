
$RootPath = "C:\Users\vi_shreshtp\AppData\Local"

Write-Host "Calculating Folder Sizes... Please Wait" -ForegroundColor Yellow

$Results = Get-ChildItem -Path $RootPath -Directory -Force |
ForEach-Object {

    $Folder = $_

    $Size = (Get-ChildItem -Path $Folder.FullName -File -Recurse -Force -ErrorAction SilentlyContinue |
             Measure-Object -Property Length -Sum).Sum

    [PSCustomObject]@{
        Folder  = $Folder.Name
        Size_GB = [math]::Round(($Size / 1GB), 2)
        Size_MB = [math]::Round(($Size / 1MB), 2)
        Path    = $Folder.FullName
    }
}

$Results |
Sort-Object Size_GB -Descending |
Format-Table Folder, Size_GB, Size_MB, Path -AutoSize
