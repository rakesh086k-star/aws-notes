$securePass = ConvertTo-SecureString "________" -AsPlainText -Force

$cred = New-Object System.Management.Automation.PSCredential ("corp.exlservice.com\________", $securePass)

Remove-Computer -Credential $cred -Force -Restart