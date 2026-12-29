
$Target = "C:\Users\Anirudh342849\Convex Dropbox"

# Administrator validation
$Admin = ([Security.Principal.WindowsPrincipal](
    [Security.Principal.WindowsIdentity]::GetCurrent()
)).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)

if (-not $Admin) {
    Write-Host "Run as Administrator" -ForegroundColor Red
    return
}

if (-not (Test-Path -LiteralPath $Target)) {
    Write-Host "Folder already deleted or not found." -ForegroundColor Yellow
    return
}

Write-Host "Target: $Target" -ForegroundColor Yellow
$Answer = Read-Host "Type DELETE-LOCAL-COPY to proceed"

if ($Answer -cne "DELETE-LOCAL-COPY") {
    Write-Host "Cancelled." -ForegroundColor Yellow
    return
}

try {
    Add-Type -TypeDefinition @'
using System;
using System.Runtime.InteropServices;

public static class CloudAPI {
    [DllImport("CldApi.dll", CharSet = CharSet.Unicode)]
    public static extern int CfUnregisterSyncRoot(string path);
}
'@

    # Unregister exact Sync Root
    $HR = [CloudAPI]::CfUnregisterSyncRoot($Target)

    Write-Host ("Unregister HRESULT: 0x{0:X8}" -f $HR)

    if ($HR -ne 0) {
        throw "Sync Root unregister failed. Folder not deleted."
    }

    # Remove remaining local folder
    if (Test-Path -LiteralPath $Target) {
        Remove-Item -LiteralPath $Target -Recurse -Force -ErrorAction Stop
    }

    if (Test-Path -LiteralPath $Target) {
        throw "Folder still exists after cleanup."
    }

    Write-Host "SUCCESS: Local Convex Dropbox folder deleted." -ForegroundColor Green
}
catch {
    Write-Host "FAILED: $($_.Exception.Message)" -ForegroundColor Red
    Write-Host "No further force deletion attempted." -ForegroundColor Yellow
}
