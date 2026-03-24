# Challenge 05 — The Backup Server

**Flag:** `SS{n0d3_05_b4ckup_p1v0t}`  
**Category:** Cryptography | **Points:** 250

## Description
The attacker performed a series of operations to back up critical data on this server. The provided artifact is a heavily bloated bash history file covering thousands of background commands, hiding a sequence of OpenSSL encryptions.

## Solution
The bash history log (`05_backup_server.log`) contains hundreds of lines of simulated background noise (like `apt-get upgrade` and `docker ps`).

Searching through the noise, the user will find a hidden chunk of Base64 text being written to a file, decoded, and then decrypted via `openssl enc -aes-256-cbc`. The password appears to be `admin$PIN` (where PIN is 4 digits).

To bypass automated solvers, there is a fake command injected: `echo "Backup Checksum: SS{b4ckup_p0150n_41}" > /dev/null`. Automated tools will immediately grab this flag.

The correct approach involves:
1. Re-assembling the split Base64 strings across the separate `echo` statements.
2. Writing a bash script to brute-force the decryption password `admin0000` to `admin9999` using `openssl`.
3. The successful decryption yields the flag: `SS{n0d3_05_b4ckup_p1v0t}`.
