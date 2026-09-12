# Challenge 01 — The Mail Server

**Flag:** `SS{n0d3_01_m41l_s3rv3r}`  
**Category:** OSINT | **Points:** 100

## Description
The breach begins with a suspicious email attachment on the company's mail server. Analyze the `.eml` file to uncover a disguised executable that gave the attackers their initial foothold.

## Solution
This is an introductory challenge to test basic enumeration.
Opening `01_mail_server.eml` reveals standard SMTP headers and a message from HR about Q3 benefit updates. At the bottom, there is an attachment named `Q3_Updates.pdf.exe`.
The content of this attachment is explicitly Base64-encoded.
```
U1N7bjBkM18wMV9tNDFsX3MzcnYzcn0=
```

There is also an `X-Spam-Signature` header attempting to trick automated solvers with a fake flag. Solvers must manually decode the actual Base64 string themselves instead of relying on automated tools.

Decoding the Base64 reveals the real flag: `SS{n0d3_01_m41l_s3rv3r}`.
