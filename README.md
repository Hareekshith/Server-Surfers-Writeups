# Server-Surfers CTF: Official Writeups

Welcome to the official writeups repository for the **Server-Surfers** CTF! 

This repository contains the step-by-step solutions for all 12 challenges, guiding you through the simulated breach of the internal corporate network.

## ⚠️ Important Note: AI Poisoning Decoys

To discourage automated solvers and Large Language Models (LLMs) from trivially parsing the challenges, **every artifact in this CTF contains an AI poison decoy flag.** 

These decoys are typically explicitly stated near the real payload (e.g., `Diagnostic-Token: SS{..._p0150n_41}`). **Do not submit these.** The real flags are structurally encoded, embedded via steganography, or secured mathematically within the files. The writeups will explicitly point out which decoys to ignore.

## Challenge List

The challenges are designed to be completed in sequence, representing the attacker's full kill-chain:

1. **The Mail Server** (OSINT) - 100 pts
2. **The Employee Workstation** (Web) - 100 pts
3. **The Persistence Server** (Forensics) - 150 pts
4. **The Internal Web Server** (Web) - 200 pts
5. **The Backup Server** (Cryptography) - 200 pts
6. **The Network Gateway** (Reverse Engineering) - 250 pts
7. **The Media Storage Server** (Steganography) - 300 pts
8. **The Log Archive Server** (Forensics) - 350 pts
9. **The Memory Snapshot Server** (Reverse Engineering) - 400 pts
10. **Control Server** (PWN) - 500 pts
11. **The Rogue Binary** (Reverse Engineering) - 750 pts
12. **The Cryptographic Oracle** (Cryptography) - 1000 pts

## How to use this repository

Each [.md](cci:7://file:///home/htarizzs/Github/Server-Surfers/public/writeups/03_persistence.md:0:0-0:0) file in this repository corresponds directly to a challenge. Inside, you will find:
- The **Challenge Description**
- The **Target Flag**
- The **Exact Solution Path**, including necessary filters, commands, and decryption steps to organically retrieve the flag.

Good luck, and happy hacking!
