# Speaker Script & Viva Q&A
## Steganography with Encryption (LSB + AES) — Project #19
### Zahoor Awan & Rahmanuddin · Advanced Information Security

**Total speaking time: about 5–7 minutes including the live demo.**
Zahoor Awan speaks first half (slides 1–6), Rahmanuddin speaks second half (slides 7–12 + demo).
Speak slowly. Short sentences are fine. If you forget a line, look at the slide heading and explain it in your own words.

---

## PART 1 — Zahoor Awan (Slides 1–6, about 3 minutes)

**Slide 1 — Title**
> Assalam-o-Alaikum. I am Zahoor Awan, and this is my partner Rahmanuddin. Our project is number 19: **Steganography with Encryption**. In simple words, we lock a secret message with AES encryption, and then we hide that locked message inside a normal picture. Nobody can see that a secret message is being sent.

**Slide 2 — Introduction**
> First, two definitions. **Steganography** means hiding information inside a normal file, like a photo. **Encryption** means scrambling information so only the key holder can read it. Our system does both. AES encrypts the message, and then LSB embedding hides it in the pixels of an image. The result is a normal-looking PNG. The receiver extracts the bits and decrypts with the shared password.

**Slide 3 — Problem Statement**
> Why is encryption alone not enough? Because encrypted data **attracts attention**. If an attacker sees ciphertext, he knows a secret exists. He can block it, delete it, or force the sender to give the password. Sometimes even the **existence** of communication must be hidden. Our solution makes the communication look completely ordinary — just a photo. And even if someone finds the hidden data, AES still protects the content. This is called **defence in depth**: two layers of security.

**Slide 4 — Research & Course Concepts**
> This project uses our course concepts directly. **Confidentiality** from the CIA triad. **Symmetric cryptography** through AES. **Hashing and key derivation** through PBKDF2. **Digital image basics**: every pixel has Red, Green and Blue values from 0 to 255. And **integrity** through the GCM authentication tag. So class theory is implemented in a working system.

**Slide 5 — Algorithms**
> Three algorithms. First, **LSB embedding**: we change only the last bit of each colour value. The colour changes by at most 1 out of 255, so the eye cannot see it. Three channels means 3 hidden bits per pixel. Capacity is width times height times 3, divided by 8 bytes.
>
> Second, **AES-256-GCM** encrypts the message **before** hiding. Its authentication tag detects any tampering, and a wrong password fails completely.
>
> Third, **PBKDF2** converts the password into a strong 256-bit key using 100,000 iterations and a random salt. Guessing the password becomes very slow.

**Slide 6 — Architecture & Flow**
> The flow is simple. Sender writes message and password. PBKDF2 makes the key. AES encrypts. The encrypted bytes are hidden bit by bit in the pixels. The image is sent like a normal photo. The receiver extracts the bits and decrypts with the same password. Everything runs locally in the browser. There is no server, so no data leaves the device.
>
> Now my partner Rahmanuddin will show the working prototype.

---

## PART 2 — Rahmanuddin (Slides 7–12 + Live Demo, about 3–4 minutes)

**Slide 7 — Implementation**
> Thank you. This is our actual working prototype, running on localhost. On the left is hide mode: original and stego images side by side — they look identical. On the right is reveal mode: the message is extracted, decrypted, and the system shows **Verified**. Now I will show this live.

**Slide 8 — Live Demo** *(do these steps on the laptop while speaking)*
> Step 1: the sample image is ready. I write a secret message: “Meet me at the library at 5 PM.”
> Step 2: I set a password and press **Encrypt and Hide**. Please compare both images — there is no visible difference. The system says 524 colour values changed, maximum change 1 out of 255.
> Step 3: I download the stego PNG. It is just a normal picture file.
> Step 4: In the Reveal tab, I load the PNG and enter the password. The original message appears, status: Verified.
> Step 5: Now a wrong password — decryption fails completely. No message is shown.
> Step 6: And a normal image with nothing hidden — the system correctly reports “No hidden message found”.

**Slide 9 — Results & Testing**
> Our measured results: the message was recovered **exactly**, character by character. Only 524 colour values changed, each by at most 1 out of 255. The sample image capacity is 93.8 kilobytes; we used only 0.1 percent. Wrong password, normal image, and tampered data were all correctly rejected.

**Slide 10 — Security, Limitations & Future Work**
> Security analysis: an attacker must first suspect the image, and then still break AES-256. But we are honest about limitations. JPEG conversion, resizing, or WhatsApp photo compression destroys the hidden bits, so the image must be sent as a PNG file. Advanced steganalysis can detect patterns if the image is filled too much. In future work, we can scatter the bits using the password and extend the system to audio and video.

**Slide 11 — Conclusion**
> To conclude: we built a working system that encrypts with AES and hides with LSB steganography. The message is invisible, and unreadable without the password. It was tested end to end. Thank you for listening. We are ready for your questions.

**Slide 12 — References** *(only if asked)*
> Our references are NIST standards for AES and GCM, the RFC for PBKDF2, LSB steganography research, and MDN documentation for the Web Crypto API.

---

## VIVA QUESTIONS & SHORT ANSWERS

**Q1. What is the difference between cryptography and steganography?**
Cryptography hides the *meaning* of a message. Steganography hides the *existence* of a message. We combine both.

**Q2. Why encrypt before hiding? Why not only hide?**
If someone extracts the hidden bits, plain text would be readable immediately. Encryption gives a second layer: extracted data is still useless without the password.

**Q3. Why LSB? Why not change bigger bits?**
The least significant bit changes a colour value by at most 1 out of 255 — invisible. Changing bigger bits would visibly distort the image.

**Q4. What is the capacity formula?**
Width × height × 3 ÷ 8 bytes, because each pixel hides 3 bits (one in R, G, B). A 640×400 image hides 93.8 KB.

**Q5. Why PNG and not JPEG?**
PNG is lossless — pixel values are stored exactly, so hidden bits survive. JPEG is lossy compression; it rewrites pixel values and destroys the hidden bits.

**Q6. What happens if the password is wrong?**
PBKDF2 derives a wrong key, and AES-GCM authentication fails. The system shows an error and no message — not even partial text.

**Q7. What is PBKDF2 and why 100,000 iterations?**
It stretches a password into a 256-bit key. Many iterations make each password guess slow, so brute-force attacks become expensive. The random salt means the same password never gives the same key twice.

**Q8. What are salt and IV?**
Salt is random data mixed into key derivation so identical passwords produce different keys. IV is a random starting value for AES-GCM so encrypting the same message twice gives different ciphertext. Both are stored inside the image header — they are not secret; the password is the secret.

**Q9. How does the receiver know where the message is?**
We embed a header first: magic marker “STG1”, salt, IV, and the ciphertext length. The receiver reads the header, then reads exactly that many bytes.

**Q10. How can this be detected? (Steganalysis)**
Statistical tests can find unnatural patterns in LSBs, especially if the image is filled near capacity. Using a small payload in a large image makes detection much harder.

**Q11. What if the image is sent on WhatsApp?**
As a photo, WhatsApp compresses it and the message is destroyed. It must be sent as a document/file so the PNG stays exact.

**Q12. Is AES symmetric or asymmetric?**
Symmetric — the same key encrypts and decrypts. That is why the password must be shared through a separate safe channel.

**Q13. What does the GCM tag do?**
It is an authentication tag that proves the ciphertext was not changed and the password is correct. Any tampering makes verification fail.

**Q14. Where does the processing happen? Is there a server?**
No server. Everything runs locally in the browser using the Web Crypto API. No message or password leaves the device.

**Q15. One real-life use case?**
Covert communication where even the existence of a message must be hidden — for example journalists or whistle-blowers sending information inside ordinary photos.

---

### Demo safety checklist (before class)
- [ ] Open the HTML file once and run hide + reveal to confirm it works on that laptop/browser.
- [ ] Keep the presentation PDF as backup if PowerPoint has a problem.
- [ ] Remember the demo password you will type (e.g. `demo1234`) — type it slowly and clearly.
- [ ] If live demo fails for any reason, show the screenshots on slide 7 and the screenshots folder.
