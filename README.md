let UserID = "user@company.com";
let TimeRange = 24h;
let UserSession = materialize(
    WVDConnections
    | where TimeGenerated > ago(TimeRange)
    | where UserName =~ UserID
    | summarize arg_max(TimeGenerated, *) by CorrelationId
    | project UserName, SessionHostName,
              CorrelationId, State
);
let VMPerformance =
    Perf
    | where TimeGenerated > ago(TimeRange)
    | where ObjectName == "Processor"
    | where CounterName == "% Processor Time"
    | where InstanceName == "_Total"
    | summarize CPU = round(avg(CounterValue),2)
        by Computer;
UserSession
| join kind=leftouter VMPerformance
    on $left.SessionHostName == $right.Computer
| project UserName, SessionHostName,
          State, CPU