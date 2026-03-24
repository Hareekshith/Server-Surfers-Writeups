# Challenge 07 — The Media Storage

**Flag:** `SS{n0d3_07_m3d14_5t3g0}`  
**Category:** Steganography | **Points:** 250

## Solution

> ⚠️ **Decoy:** `SS{st3g0_p0150n_41}` is a fake flag embedded in the file's trailing data. Ignore it.

The real flag is hidden inside the image using `steghide`. The password is derived from the EXIF metadata.

1. Run `exiftool 07_media_storage.jpg` and find the `Model` field → `Canon EOS 5D Mark IV`.
2. Take the **MD5 hash** of that exact string:
   ```bash
   echo -n "Canon EOS 5D Mark IV" | md5sum
   ```
3. Use that hash as the password to extract:
   ```bash
   steghide extract -sf 07_media_storage.jpg -p <md5_hash>
   ```
4. The extracted file contains the flag.

**Flag:** `SS{n0d3_07_m3d14_5t3g0}`
