WVDConnections
| where TimeGenerated > ago(24h)
| where UserName =~ "Kavita79781@exlservice.com"
| summarize arg_max(TimeGenerated, *) by CorrelationId
| project TimeGenerated,
          UserName,
          SessionHostName,
          State,
          CorrelationId
| order by TimeGenerated desc