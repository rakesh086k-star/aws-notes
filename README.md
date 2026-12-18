let UserID = "Mukesh222541@exlservice.com";
let Connections =
    WVDConnections
    | where TimeGenerated > ago(24h)
    | where UserName =~ UserID
    | summarize arg_max(TimeGenerated, *) by CorrelationId
    | project UserName, SessionHostName, CorrelationId;

WVDConnectionNetworkData
| where TimeGenerated > ago(24h)
| join kind=inner Connections on CorrelationId
| project TimeGenerated,
          UserName,
          SessionHostName,
          EstRoundTripTimeInMs,
          EstAvailableBandwidthKBps,
          CorrelationId
| order by TimeGenerated desc






Perf
| where TimeGenerated > ago(24h)
| summarize
    TotalRecords = count()
    by ObjectName, CounterName
| order by ObjectName asc

