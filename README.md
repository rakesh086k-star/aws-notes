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




Perf
| where TimeGenerated > ago(24h)
| where ObjectName in ("Processor", "Memory")
| where CounterName contains "Processor Time"
    or CounterName in ("% Committed Bytes In Use", "Available MBytes")
| summarize
    AverageValue = round(avg(CounterValue), 2),
    MaximumValue = round(max(CounterValue), 2)
    by Computer, ObjectName, CounterName, InstanceName
| order by Computer asc


Perf
| where TimeGenerated > ago(24h)
| where ObjectName contains "Processor"
    or CounterName contains "Processor"
| summarize Records=count()
    by ObjectName, CounterName, InstanceName
| order by ObjectName asc

