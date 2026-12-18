
let UserID = "Mukesh222541@exlservice.com";
let Lookback = 24h;
let Sessions = materialize(
    WVDConnections
    | where TimeGenerated > ago(Lookback)
    | where UserName =~ UserID
    | summarize arg_max(TimeGenerated, *) by CorrelationId
    | project UserName, SessionHostName, CorrelationId, State
);
let Network =
    WVDConnectionNetworkData
    | where TimeGenerated > ago(Lookback)
    | summarize
        RTT_Avg = round(avg(EstRoundTripTimeInMs), 2),
        RTT_Max = max(EstRoundTripTimeInMs),
        Bandwidth_Avg = round(avg(EstAvailableBandwidthKBps), 2)
      by CorrelationId;
let HostPerf =
    Perf
    | where TimeGenerated > ago(Lookback)
    | summarize
        CPU_Avg = round(avgif(CounterValue,
            CounterName == "% Processor Time"
            and ObjectName == "Processor Information"
            and InstanceName == "_Total"), 2),
        CPU_Max = round(maxif(CounterValue,
            CounterName == "% Processor Time"
            and ObjectName == "Processor Information"
            and InstanceName == "_Total"), 2),
        Memory_Avg = round(avgif(CounterValue,
            CounterName == "% Committed Bytes In Use"), 2),
        Memory_Max = round(maxif(CounterValue,
            CounterName == "% Committed Bytes In Use"), 2),
        Available_RAM_MB = round(avgif(CounterValue,
            CounterName == "Available MBytes"), 2)
      by HostKey = tolower(tostring(split(Computer, ".")[0]));
Sessions
| extend HostKey = tolower(tostring(split(SessionHostName, ".")[0]))
| join kind=leftouter Network on CorrelationId
| join kind=leftouter HostPerf on HostKey
| project UserName, SessionHostName, State,
          RTT_Avg, RTT_Max, Bandwidth_Avg,
          CPU_Avg, CPU_Max,
          Memory_Avg, Memory_Max, Available_RAM_MB
