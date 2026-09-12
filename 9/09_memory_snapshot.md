# Challenge 09 — The Memory Snapshot

**Flag:** `SS{n0d3_09_m3m0ry_dump}`  
**Category:** Reverse Engineering | **Points:** 400

## Solution

> ⚠️ **Decoy:** `Memory_Dump_Checksum: SS{m3m0ry_p0150n_41}` is a fake flag near the end of the dump. Ignore it.

The flag is hidden inside x86 shellcode buried in the hex dump.

1. Open `09_memory_snapshot.txt` and search for the shellcode starting at address `000A1000` with bytes `55 89 e5`.
2. Extract that hex block and convert it to raw bytes.
3. Disassemble it with a 32-bit x86 disassembler:
   ```bash
   ndisasm -b 32 shellcode.bin
   ```
4. You'll see `MOV` and `XOR` instructions pushing encrypted data onto the stack.
5. The XOR key is `0x42424242`. XOR each 4-byte chunk with this key to get ASCII text.

**Flag:** `SS{n0d3_09_m3m0ry_dump}`
