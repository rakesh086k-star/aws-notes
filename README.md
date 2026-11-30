Get-ADComputer -Identity "HOSTNAME" -Properties DistinguishedName |
Select-Object -ExpandProperty DistinguishedName