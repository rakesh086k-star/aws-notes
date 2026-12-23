let TargetUPN = "user@domain.com";
WVDConnections
| where TimeGenerated between (startofday(ago(1d)) .. startofday(now()))
| where UserName =~ TargetUPN
| where State == "Connected"
| summarize
    LoginTime = min(TimeGenerated),
    LastConnection = max(TimeGenerated),
    TotalConnections = count()
    by UserName, SessionHostName
| project UserName, SessionHostName, LoginTime, LastConnection, TotalConnections
| order by LoginTime desc