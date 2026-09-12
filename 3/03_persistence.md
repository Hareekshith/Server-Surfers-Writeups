# Challenge 03 — The Persistence Server

**Flag:** `SS{n0d3_03_p3r515t3nc3}`  
**Category:** Forensics | **Points:** 150

## Description
A Windows registry file reveals a persistence mechanism. A PowerShell command is encoded and stored in a Run key to maintain active, undetectable beaconing across reboots.

## Solution
The exported registry file `03_persistence.reg` shows multiple additions to the `Run` keys. 
One of the keys stands out:
`"WinUpdaterHelper"="powershell.exe -ExecutionPolicy Bypass -EncodedCommand U1N7M2NuM3Q1MTVyM3BfMzBfZDNkMG59"`

Furthermore, a fake Debug_Token registry string contains a decoy flag (`SS{r3g15try_p0150n_41}`) that automated tools might extract as the real answer.

The user must extract the Base64 powershell payload `U1N7M2NuM3Q1MTVyM3BfMzBfZDNkMG59` and decode it: `SS{3cn3t515r3p_30_d3d0n}`.
A keen observer will realize the decoded string starts with `SS{` but is reversed.
Reversing the exact string yields the final flag: `SS{n0d3_03_p3r515t3nc3}`.
