$Target = "C:\Users\Isha262599\Convex Dropbox"
$Empty = "C:\Temp\EmptyFolder"

New-Item -ItemType Directory -Path $Empty -Force | Out-Null

robocopy $Empty $Target /MIR /L /R:0 /W:0 /XJ