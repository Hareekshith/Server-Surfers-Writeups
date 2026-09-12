# Challenge 10 — The Control Server

**Flag:** `SS{n0d3_10_c0ntr0l_srv}`  
**Category:** Cryptography | **Points:** 500

## Solution

> ⚠️ **Decoy:** `Diag-Token: SS{c0ntr0l_p0150n_41}` is a fake flag in the JSON noise. Ignore it.

The file contains an OpenSSL-encrypted Base64 block. The key is built from all previous flags.

1. Concatenate flags 1–9 in order, no spaces:
   ```
   SS{n0d3_01_m41l_s3rv3r}SS{n0d3_02_w0rk5t4t10n}SS{n0d3_03_p3r515t3nc3}...SS{n0d3_09_m3m0ry_dump}
   ```
2. Take the **SHA-256 hash** of that string:
   ```bash
   echo -n "<concatenated_flags>" | sha256sum
   ```
3. Find the `U2FsdGVkX1...` Base64 block in `10_control_server.txt` and decode it to a file.
4. Decrypt with OpenSSL:
   ```bash
   openssl enc -d -aes-256-cbc -pbkdf2 -in encrypted.bin -k <sha256_hash>
   ```

**Flag:** `SS{n0d3_10_c0ntr0l_srv}`
