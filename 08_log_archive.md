# Challenge 08 — The Log Archive

**Flag:** `SS{n0d3_08_l0g_4rch1v3}`  
**Category:** Scripting | **Points:** 350

## Solution

> ⚠️ **Decoy:** `SS{l0g_4rch1v3_p0150n_41}` is a fake flag planted in a log entry. Ignore it.

The flag is scattered across specific log lines. Write a script to:

1. Parse `08_log_archive.log` (50,000 lines).
2. Filter for lines with HTTP status code **`404`**.
3. From those, keep only lines where the **response byte size is a prime number**.
4. From each matching line, take the **first character of the User-Agent string**.
5. Concatenate all those characters in order.

**Flag:** `SS{n0d3_08_l0g_4rch1v3}`
