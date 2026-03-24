# Challenge 02 — The Employee Workstation

**Flag:** `SS{n0d3_02_w0rk5t4t10n}`  
**Category:** Web | **Points:** 100

## Description
Logs from a compromised workstation show suspicious command execution. A PowerShell payload is embedded in the final Sysmon log line. 

## Solution
The file `02_workstation_cmd.log` shows network connections, logon events, and process spawns. 

Near the end of the log, an `[INFO] Diagnostic Override` block explicitly attempts to inject a decoy flag. If a player relies purely on automated text extraction, their tools will output the fake `SS{w0rk5t4t10n_h4lluc1n4t10n}` flag.

The real challenge is the final `[CRITICAL]` Sysmon blocked execution warning which contains a Base32 Payload:
`KNJXW3RQMQZV6MBSL53TA4TLGV2DI5BRGBXH2===`

A standard Base32 decode instantly yields the true flag: `SS{n0d3_02_w0rk5t4t10n}`.
