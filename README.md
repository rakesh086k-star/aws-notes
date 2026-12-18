let UserID = "Kavita79781";
let Sessions = materialize(
    WVDConnections
    | where TimeGenerated > ago(24h)
    | where UserName contains UserID
    | summarize arg_max(TimeGenerated, *) by CorrelationId
    | extend HostKey = tolower(tostring(split(SessionHostName, ".")[0]))
    | project TimeGenerated, UserName, SessionHostName,
              HostKey, CorrelationId, State
);
let CPU = 
    Perf
    | where TimeGenerated > ago(24h)
    | where ObjectName == "Processor"
    | where CounterName == "% Processor Time"
    | where InstanceName == "_Total"
    | extend HostKey = tolower(tostring(split(Computer, ".")[0]))
    | summarize CPU_Avg = round(avg(CounterValue),2),
                CPU_Max = round(max(CounterValue),2)
      by HostKey;
let Memory =
    Perf
    | where TimeGenerated > ago(24h)
    | where CounterName == "% Used Memory"
    | extend HostKey = tolower(tostring(split(Computer, ".")[0]))
    | summarize Memory_Avg = round(avg(CounterValue),2)
      by HostKey;
Sessions
| join kind=leftouter CPU on HostKey
| join kind=leftouter Memory on HostKey
| project TimeGenerated, UserName, SessionHostName,
          State, CPU_Avg, CPU_Max, Memory_Avg
| order by TimeGenerated desc
