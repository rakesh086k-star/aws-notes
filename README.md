WVDConnections
| where TimeGenerated > ago(24h)
| summarize arg_max(TimeGenerated, *) by CorrelationId
| project TimeGenerated,
          UserName,
          SessionHostName,
          State,
          CorrelationId
| order by TimeGenerated desc
| take 20