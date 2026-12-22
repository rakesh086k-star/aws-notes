Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain


Test-ComputerSecureChannel -Verbose


nltest /dsgetdc:corp.exlservice.com


nltest /sc_verify:corp.exlservice.com



$cred = Get-Credential

Test-ComputerSecureChannel -Repair -Credential $cred -Verbose




$cred = Get-Credential

Add-Computer -DomainName "corp.exlservice.com" `
-Credential $cred `
-Force `
-Restart
