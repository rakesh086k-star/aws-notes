let UserID = "user@company.com";
let TimeRange = 24h;

let UserSession =
    WVDConnections
    | where TimeGenerated > ago(TimeRange)
    | where UserName =~ UserID
    | summarize arg_max(TimeGenerated, *) by CorrelationId
    | project UserName, SessionHostName, CorrelationId,
              State, ConnectionType;

let VMPerformance =
    Perf
    | where TimeGenerated > ago(TimeRange)
    | where ObjectName == "Processor"
    | where CounterName == "% Processor Time"
    | where InstanceName == "_Total"
    | summarize CPU = round(avg(CounterValue),2)
        by Computer;

let Memory =
    Perf
    | where TimeGenerated > ago(TimeRange)
    | where CounterName == "% Used Memory"
    | summarize Memory = round(avg(CounterValue),2)
        by Computer;

let Network =
    WVDConnectionNetworkData
    | where TimeGenerated > ago(TimeRange)
    | summarize RTT = round(avg(EstRoundTripTimeInMs),2),
                Bandwidth = round(avg(EstAvailableBandwidthKBps),2)
        by CorrelationId;

let Errors =
    WVDErrors
    | where TimeGenerated > ago(TimeRange)
    | summarize ErrorCount = count(),
                ErrorDetails = make_set(CodeSymbolic, 5)
        by CorrelationId;

UserSession
| join kind=leftouter (
    VMPerformance
) on $left.SessionHostName == $right.Computer
| join kind=leftouter (
    Memory
) on $left.SessionHostName == $right.Computer
| join kind=leftouter Network on CorrelationId
| join kind=leftouter Errors on CorrelationId
| project UserName, SessionHostName, State,
          CPU, Memory, RTT, Bandwidth,
          ErrorCount, ErrorDetails