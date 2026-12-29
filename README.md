$Target = "C:\Users\Anirudh342849\Convex Dropbox"

# Check Administrator
$Admin = ([Security.Principal.WindowsPrincipal] `
    [Security.Principal.WindowsIdentity]::GetCurrent()
).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)

if (-not $Admin) {
    Write-Host "Run PowerShell as Administrator" -ForegroundColor Red
    return
}

if (-not (Test-Path -LiteralPath $Target)) {
    Write-Host "Folder does not exist" -ForegroundColor Yellow
    return
}

Write-Host "Target: $Target" -ForegroundColor Yellow
$Confirm = Read-Host "Type DELETE-LOCAL-COPY to continue"

if ($Confirm -cne "DELETE-LOCAL-COPY") {
    Write-Host "Cancelled" -ForegroundColor Yellow
    return
}

# Call Microsoft Cloud Files API
Add-Type -TypeDefinition @'
using System;
using System.Runtime.InteropServices;

public static class CloudCleanupAPI {
    [DllImport("CldApi.dll", CharSet = CharSet.Unicode)]
    public static extern int CfUnregisterSyncRoot(string path);
}
'@

$Result = [CloudCleanupAPI]::CfUnregisterSyncRoot($Target)

Write-Host ("Unregister HRESULT: 0x{0:X8}" -f $Result)

if ($Result -ne 0) {
    Write-Host "Sync Root unregister failed. No folder deletion attempted." -ForegroundColor Red
    return
}

Write-Host "Sync Root unregistered successfully." -ForegroundColor Green

# Remove remaining local files and folder
try {
    Remove-Item -LiteralPath $Target -Recurse -Force -ErrorAction Stop

    if (-not (Test-Path -LiteralPath $Target)) {
        Write-Host "SUCCESS: Convex Dropbox deleted locally." -ForegroundColor Green
    }
    else {
        Write-Host "Folder still exists. Check manually." -ForegroundColor Red
    }
}
catch {
    Write-Host "Deletion error: $($_.Exception.Message)" -ForegroundColor Red
}