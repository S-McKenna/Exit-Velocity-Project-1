# Splunk Saved Searches and Useful Queries

## Windows logon failures
```
index=windows sourcetype=WinEventLog:Security EventCode=4625
| stats count by Account_Name, Workstation_Name, Failure_Reason
```

## New local admin creation
```
index=windows sourcetype=WinEventLog:Security EventCode=4720 OR EventCode=4732 OR EventCode=4728
| stats count by Account_Name, Target_Account_Name, EventCode
```

## PowerShell execution
```
index=windows sourcetype=WinEventLog:Security EventCode=4104
| stats count by Hostname, Message
```
