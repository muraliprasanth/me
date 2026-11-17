# Future issue prevention: me

Written 2026-11-17. Update it when a limit or a risk changes.

| Limit or risk | Detail | What happens | Prevention |
|---|---|---|---|
| Only the encrypted page is here | `index.html` holds ciphertext (AES-256-GCM, key from email and password through PBKDF2, 600,000 rounds) | The password is the only lock | Keep it long and never reuse it |
| The ciphertext is public for good | Anyone can download it, and old commits keep old versions | It can be guessed offline; changing the password later does not protect copies already taken | Do not put in the page anything that must stay secret for ever |
| The readable source is not in this repo | It is kept outside git | If that copy is lost, the page can only be recovered by decrypting this one | Keep an encrypted backup of the source |
| Never commit the readable page | This repo is public | It would be public for good | Commit only the built `index.html` |
| Page size | Photos are embedded inside the ciphertext | A large page loads slowly on a phone | Keep each photo small |
