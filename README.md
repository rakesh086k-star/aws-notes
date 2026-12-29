Get-Content "C:\ProgramData\ConvexCleanup\Cleanup_20261229_164730.log" -Tail 100




Import-Csv "C:\ProgramData\ConvexCleanup\Report_20261229_164730.csv" | Format-List *