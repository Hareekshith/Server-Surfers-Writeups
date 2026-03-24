# Challenge 06 — The Network Gateway

**Flag:** `SS{n0d3_06_n3tw0rk_g4t3}`  
**Category:** Network | **Points:** 300

## Solution

> ⚠️ **Decoy:** `Diagnostic-Token: SS{pcap_h4lluc1n4t10n_41}` is a fake flag injected into a raw packet. Ignore it.

The real flag is hidden using **TCP Sequence Number Steganography**.

1. Open `06_network_gateway.pcap` in Wireshark or use `tshark`/`scapy`.
2. Filter for **TCP SYN packets** going to `8.8.8.8`:
   ```
   ip.dst == 8.8.8.8 && tcp.flags.syn == 1
   ```
3. For each matching packet, grab the **Initial Sequence Number (ISN)**.
4. Do `ISN % 256` → this gives you an ASCII character code.
5. Convert all the character codes to text.

**Flag:** `SS{n0d3_06_n3tw0rk_g4t3}`
