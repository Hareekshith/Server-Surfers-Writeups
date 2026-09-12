# Challenge 04 — The Internal Web Server

**Flag:** `SS{n0d3_04_1nt3rn4l_w3b}`  
**Category:** Web | **Points:** 200

## Description
The leaked `.env` file from an internal admin panel exposes database credentials and an encoded ciphertext string. 

## Solution
The environment variables exposed in `04_internal_web.env` provide multiple false trails, including `JWT_SECRET` and fake flags injected specifically to distract automated analysis (`SS{f4k3_3nv_fl4g_f0r_b0t5}`). Automated tools parsing this file will fixate on the commented text and output the decoy.

The actual payload rests at the bottom under `DEBUG_PAYLOAD`.
`53537b6e3064335f30345f316e7433726e346c5f7733627d`

By simply converting these raw hex bytes into ASCII text, the flag emerges: `SS{n0d3_04_1nt3rn4l_w3b}`.
