# Challenge 11 — The Rogue Binary

**Flag:** `SS{n0d3_11_r0gu3_b1n4ry}`  
**Category:** Reverse Engineering | **Points:** 750

## Solution

> ⚠️ **Decoy:** `SS{r0gu3_p0150n_41}` is a fake flag embedded in the binary's string data. Ignore it.

1. **Bypass anti-debug:** The binary calls `ptrace(PTRACE_TRACEME)` to block debuggers. Patch the conditional jump after the `ptrace` call from `JNE` → `JMP`, or use `LD_PRELOAD` to hook `ptrace` to return 0.
2. **Find the cipher:** Open in Ghidra/IDA. Locate the main loop — it runs a 4-round Feistel-like XOR cipher over an encrypted byte array using the constant `0xDEADBEEFCAFEBABE`.
3. **Decrypt:** Script the inverse Feistel rounds to decrypt the array.

**Flag:** `SS{n0d3_11_r0gu3_b1n4ry}`
