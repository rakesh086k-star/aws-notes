let UserID = "Kavita79781@exlservice.com";
let Lookback = 24h;

let Sessions = materialize(
    WVDConnections
    | where TimeGenerated > ago(Lookback)
    | where UserName =~ UserID
    | summarize arg_max(TimeGenerated, *) by CorrelationId
    | extend HostKey = tolower(tostring(split(SessionHostName, ".")[0]))
    | project UserName, SessionHostName, HostKey,
              CorrelationId, State, TimeGenerated
);

let Performance =
    Perf
    | where TimeGenerated > ago(Lookback)
    | where CounterName in ("% Processor Time", "% Used Memory")
    | extend HostKey = tolower(tostring(split(Computer, ".")[0]))
    | summarize
        CPU_Avg = round(avgif(CounterValue,
            CounterName == "% Processor Time"
            and InstanceName == "_Total"), 2),
        Memory_Avg = round(avgif(CounterValue,
            CounterName == "% Used Memory"), 2)
      by HostKey;

let Network =
    WVDConnectionNetworkData
    | where TimeGenerated > ago(Lookback)
    | summarize
        RTT_ms = round(avg(EstRoundTripTimeInMs), 2),
        Bandwidth_KBps = round(avg(EstAvailableBandwidthKBps), 2)
      by CorrelationId;

let Errors =
    WVDErrors
    | where TimeGenerated > ago(Lookback)
    | summarize
        ErrorCount = count(),
        ErrorDetails = make_set(CodeSymbolic, 5)
      by CorrelationId;

Sessions
| join kind=leftouter Performance on HostKey
| join kind=leftouter Network on CorrelationId
| join kind=leftouter Errors on CorrelationId
| extend ErrorCount = coalesce(ErrorCount, 0)
| project TimeGenerated, UserName, SessionHostName,
          State, CPU_Avg, Memory_Avg,
          RTT_ms, Bandwidth_KBps,
          ErrorCount, ErrorDetails
| order by TimeGenerated desc