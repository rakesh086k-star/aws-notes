
$Paths = @(
    "$env:LOCALAPPDATA\Docker",
    "$env:LOCALAPPDATA\DockerDesktop",
    "$env:USERPROFILE\.docker"
)

foreach ($Path in $Paths) {
    if (Test-Path $Path) {
        Get-ChildItem $Path -Filter "*.vhdx" -Recurse -Force -ErrorAction SilentlyContinue |
        Select-Object FullName,
        @{N="Size_GB";E={[math]::Round($_.Length/1GB,2)}}
    }
}
