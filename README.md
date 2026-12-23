Remove-Computer -UnjoinDomainCredential $unjoinCred -WorkgroupName "WORKGROUP" -PassThru -Verbose -Force -Restart





Test-ComputerSecureChannel -Repair -Credential $unjoinCred -Verbose