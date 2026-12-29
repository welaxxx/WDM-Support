# Security Policy

Please do **not** report security vulnerabilities in a public GitHub issue.

Use GitHub's **Private vulnerability reporting** tab in this repository or contact us directly at:

- **Security Email:** [info@welaxxx.com](mailto:info@welaxxx.com)

## Verifying Official WDM Releases

Official macOS desktop installers and cryptographic SHA-256 verification checksums are published strictly in two places:

- **Official Website:** https://welaxxx.com/wdm.html
- **Official GitHub Release Mirror:** https://github.com/welaxxx/WDM-Releases

Before running any downloaded macOS DMG from GitHub, verify its SHA-256 checksum against `SHA256SUMS.txt` in [`welaxxx/WDM-Releases`](https://github.com/welaxxx/WDM-Releases):

```bash
shasum -a 256 -c SHA256SUMS.txt
```

> **Important Security Notice regarding WDM for Android:** WDM for Android is distributed **privately** only to verified WDM macOS / Windows licence owners upon email verification (`info@welaxxx.com`). Do **not** trust third-party websites, Telegram channels, or unofficial GitHub repositories claiming to mirror WDM APKs, cracks, or modified installers.

## What to Include in a Vulnerability Report

- A clear description of the vulnerability
- Affected WDM version, platform (macOS / Windows / Android / Browser Extension), and OS version
- Steps to reproduce and potential impact
- Redacted screenshots or proof of concept (never include real licence keys, cookies, passwords, authorization headers, or private download URLs)

We acknowledge credible reports promptly and investigate them privately.
