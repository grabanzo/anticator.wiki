# Privacy Policy

**Anticator** is a 2FA authenticator app. Here's the short version: **I don't collect anything**.

## What data does Anticator collect?

None. Zero. Nada.

The app works entirely offline. There's no server, no analytics, no tracking. I literally have no way to know who uses this app or what accounts you have.

## Where is my data stored?

Everything stays on your iPhone:

- Your OTP secrets go into the iOS Keychain (the same secure place where your passwords live)
- Account names and settings are stored locally
- If you set up a PIN, only a hash is stored (not the actual PIN)

## What about backups?

When you export a backup, it's encrypted with your password using AES-256. The file goes wherever you choose to save it (iCloud, Dropbox, wherever). I never see it.

## Face ID / Touch ID?

iOS handles all of that. I just ask iOS "is this the right person?" and get a yes/no answer. I never touch your biometric data.

## Why should I trust you?

The code is open source: https://github.com/grabanzo/anticator

You can read every line. If I were doing something sketchy, anyone could call me out.

## Contact

Questions? Open an issue on GitHub or email me at [tu-email].

---

*Last updated: January 2026*
