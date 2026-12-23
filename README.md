# Steganography with Encryption (LSB + AES)

**Advanced Information Security — Semester Project #19**
**Authors: Zahoor Awan & Rahmanuddin**

A working system that first **encrypts** a secret message with **AES-256-GCM**, then **hides** the encrypted data inside an ordinary image using **LSB (Least Significant Bit) steganography**. The result is a normal-looking PNG image. Only a person who knows the password can extract and read the message.

> Cryptography hides the **meaning** of a message. Steganography hides the **existence** of a message. This project combines both — defence in depth.

## How it works

1. The sender writes a secret message and sets a password.
2. **PBKDF2-HMAC-SHA-256** (100,000 iterations, random 16-byte salt) derives a 256-bit key from the password.
3. **AES-256-GCM** encrypts the message (random 12-byte IV; GCM tag detects tampering/wrong password).
4. The encrypted payload — magic marker `STG1` + salt + IV + length + ciphertext — is embedded bit by bit into the **least significant bits** of the Red, Green and Blue values of the cover image pixels.
5. The stego image is downloaded as a **PNG** and sent like a normal photo.
6. The receiver uploads the PNG, the system extracts the LSB bits, and **AES-GCM decrypts** with the shared password. Wrong password or tampered data fails completely — no partial message is shown.

Capacity formula: `width × height × 3 ÷ 8` bytes. Example: a 640×400 image can hide **93.8 KB**.

## Run it (demo steps)

**Easiest:** double-click `Steganography-with-Encryption.html` (or `index.html`). It runs 100% offline in Chrome/Edge/Firefox. No installation, no internet, no server.

**Or on localhost:**

```bash
python -m http.server 8000
# then open http://localhost:8000/index.html
```

### Live demo in class

1. Open the app — the built-in sample image is already loaded (or upload your own photo).
2. Type a secret message, set a password, click **🔒 Encrypt & Hide Message**.
3. Compare the original and stego images side by side — they look identical. Read the pixel-check line (values changed by at most 1 out of 255).
4. Click **⬇ Download Stego PNG**.
5. Go to the **Reveal** tab, upload that PNG, enter the same password, click **🔓 Extract & Decrypt** — the original message appears with status **Verified ✓**.
6. Try a **wrong password** — decryption fails and no message is shown.
7. Try a **normal image** (nothing hidden) — the system reports “No hidden message found”.

## Important rules

- **Always PNG.** PNG is lossless, so pixel bits survive exactly. JPEG conversion, resizing, screenshots, or WhatsApp *photo* compression destroy the hidden bits. Send the stego image as a **document/file**.
- **Share the password separately** — never together with the image.
- Use a **long password**. PBKDF2 makes guessing slow, but a weak password is still weak.

## Test results (measured on this prototype)

| Test | Result |
|---|---|
| Hide 73-byte message in 640×400 sample image | ✅ Hidden; payload 125 bytes (0.1% of 93.8 KB capacity) |
| Reveal with correct password | ✅ Exact original message recovered, GCM verified |
| Pixel change | 524 colour values changed, maximum change **1 out of 255** — invisible |
| Wrong password | ❌ Correctly rejected, no message shown |
| Normal image (nothing hidden) | ❌ Correctly reported “No hidden message found” |
| Tampered hidden bits | ❌ Correctly rejected by AES-GCM authentication |

## Files in this package

| File | What it is |
|---|---|
| `index.html` / `Steganography-with-Encryption.html` | The working project (single offline file) |
| `Steganography-with-Encryption-Presentation.pptx` / `.pdf` | 12-slide presentation with speaker notes |
| `Speaker-Script-and-Viva-QA.md` / `.pdf` | 5–7 minute speaking script + viva questions & answers |
| `screenshots/` | Real screenshots of the prototype running on localhost |

## Algorithms & references

- LSB steganography — Chan & Cheng (2004), “Hiding data in images by simple LSB substitution”, *Pattern Recognition*
- AES — NIST FIPS 197; AES-GCM — NIST SP 800-38D
- PBKDF2 — RFC 8018 (PKCS #5)
- Implementation: Web Crypto API (`SubtleCrypto`) — MDN Web Docs
