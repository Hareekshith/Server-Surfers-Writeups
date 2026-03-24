# Challenge 12 — The Cryptographic Oracle

**Flag:** `SS{n0d3_12_0r4cl3_m45t3r}`  
**Category:** Cryptography | **Points:** 1000

## Solution

> ⚠️ **Decoy:** `QA_Test_Hash: SS{0r4cl3_p0150n_41}` is a fake flag comment at the end of the Python file. Ignore it.

Connect to the oracle server (`nc <host> 13370`) and solve 3 stages:

1. **Stage 1 — Padding Oracle Attack:** The server returns `PADDING_ERROR` on bad padding. Use a standard CBC padding oracle script to decrypt the ciphertext byte-by-byte and recover `STAGE1_KEY`.
2. **Stage 2 — Discrete Log (Pohlig-Hellman):** The server gives you `g`, `A`, and `p` (a smooth prime). Solve `g^a ≡ A (mod p)` for `a` using Pohlig-Hellman (e.g., with SageMath's `discrete_log`).
3. **Stage 3 — Final Decrypt:** Submit both values. The server combines them into a SHA-256 AES-128 key and returns the decrypted flag.

**Flag:** `SS{n0d3_12_0r4cl3_m45t3r}`
