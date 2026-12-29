$RegistryPaths = @(
    "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\SyncRootManager",
    "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\SyncRootManager"
)

foreach ($Path in $RegistryPaths) {

    Write-Host "`nChecking: $Path" -ForegroundColor Cyan

    if (Test-Path $Path) {

        Get-ChildItem -LiteralPath $Path -Recurse -ErrorAction SilentlyContinue |
        ForEach-Object {
            $Key = $_
            $Values = Get-ItemProperty -LiteralPath $Key.PSPath -ErrorAction SilentlyContinue

            foreach ($Property in $Values.PSObject.Properties) {
                if ($Property.Value -is [string] -and
                    $Property.Value -match "Dropbox|Convex|Anirudh") {

                    [PSCustomObject]@{
                        RegistryKey = $Key.Name
                        Property    = $Property.Name
                        Value       = $Property.Value
                    }
                }
            }
        }
    }
    else {
        Write-Host "Registry path not found" -ForegroundColor Yellow
    }
}