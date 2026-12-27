# AES Image Tools

**Encrypt and decrypt image files with a password, from a small desktop app.**

![Python](https://img.shields.io/badge/python-3-blue)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-FFD43B)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Pick an image, type a password, and get back a scrambled file that only the same password can open. Built with Python and a simple Tkinter window.

## How it works

- Your password becomes a key with **PBKDF2-HMAC-SHA256** (100,000 rounds) and a fresh random **salt**.
- The image is encrypted with **AES** in **CFB** mode, using a fresh random **IV**.
- The salt and IV are stored at the start of the output file, so decryption needs only the file and the password.

> [!NOTE]
> This hides the contents (confidentiality). It does not detect tampering — CFB has no built-in integrity check, so a changed file won't be flagged, only decrypt to garbage. It's a learning project, not a tool for protecting high-value data.

## Run it

```bash
git clone https://github.com/CipherxHub/AES-Tools.git
cd AES-Tools
pip install cryptography
python final.py
```

Then in the window:
1. Choose **Encrypt** or **Decrypt**.
2. Select the image.
3. Enter the password and choose where to save.

Use the same password to decrypt that you used to encrypt — there is no recovery if you forget it.

## In this repo

`Cipher.jpg`, `encrypted.png` and `decrypted.jpg` are a worked example. `Project Report.pdf` is the original write-up from the coursework this started as.

## License

[MIT](LICENSE)
