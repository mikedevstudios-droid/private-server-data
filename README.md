# 🛡️ Private Server Panel

A free, single-file secure dashboard for self-hosted home servers.  
No backend. No accounts. No subscriptions. Just drop an HTML file on your server.

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![Single file](https://img.shields.io/badge/delivery-single%20HTML%20file-blue)

---

## ✨ Features

- 🔐 **TOTP 2FA** (RFC 6238) — Google Authenticator compatible, pure JS (no library)
- 🔢 **6-digit emergency PIN** — SHA-256 hashed, stored only in your browser
- 🫆 **Biometric login** — WebAuthn / fingerprint / Face ID (HTTPS only)
- 🔒 **Lockout protection** — 3-minute lockout after 3 failed attempts
- 🌐 **Service dashboard** — quick links, copy URLs, Docker commands at a glance
- ⚙️ **Configuration wizard** — no hardcoded values, set up your own services
- 🌍 **Bilingual** — English and Italian (more can be added)
- 📱 **Responsive** — works on mobile and desktop
- 🌙 **Dark theme** — always dark, easy on the eyes
- 🔓 **100% offline** — works from `file://`, `localhost`, or served over HTTPS

---

## 🚀 Quick start

1. **Download** `panel.html`
2. **Open** it in your browser — from `file://`, a local web server, or Tailscale
3. **Configure** your server name, Tailscale IP and services on first run
4. **Set up** TOTP, PIN and (optionally) biometric login
5. Done — your secure dashboard is ready

### Serve over HTTP (Python)
```bash
cd /path/to/panel
python -m http.server 8080
# then open http://localhost:8080/panel.html
```

### Serve over HTTP (Node.js)
```bash
npx serve .
```

---

## ⚙️ Configuration

On first launch, a **configuration wizard** walks you through:

| Field | Description |
|-------|-------------|
| Server name | The title shown on login and dashboard |
| Tailscale / VPN IP | Your VPN IP (optional) |
| Services | Add any number of services (name, URL, Docker folder, container name) |
| Language | English or Italiano |

All configuration is stored in **your browser's `localStorage`** — nothing leaves your machine.

---

## 🔐 Security model

| What | Where | How |
|------|-------|-----|
| TOTP secret | `localStorage` (browser) | Used only to verify codes client-side |
| PIN | `localStorage` (browser) | Stored as **SHA-256 hash** (never plain text) |
| Biometric credential ID | `localStorage` (browser) | WebAuthn public-key reference only |
| Configuration | `localStorage` (browser) | Plain JSON — no passwords or secrets |

> **Nothing is sent to any server.** All cryptography runs in your browser.

### TOTP implementation
- Pure JavaScript SHA-1 and HMAC-SHA1 (no external crypto library)
- BigInt counter encoding — no floating-point precision loss
- RFC 6238 compliant with ±1 window drift tolerance

### Biometric (WebAuthn)
- Requires **HTTPS** or **localhost** — intentionally unavailable on `file://` for security
- Platform authenticator only (`authenticatorAttachment: 'platform'`)
- If unavailable, the panel gracefully falls back to TOTP + PIN

---

## 🏗️ Stack

| Component | Technology |
|-----------|-----------|
| UI | Vanilla HTML + CSS + JS — no framework |
| TOTP | Pure JS SHA-1 / HMAC-SHA1 / BigInt |
| PIN hashing | Pure JS SHA-256 |
| QR code | [qrcode.js](https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js) (CDN) |
| Fonts | Google Fonts (JetBrains Mono + Inter) |
| State | `localStorage` |
| Biometric | WebAuthn (browser native) |

---

## 💡 Recommended use case

This panel is designed for a **home server** setup like:

```
Your PC (Windows / Linux / macOS)
  └── Docker
        ├── Nextcloud     (private cloud storage)
        ├── Vaultwarden   (password manager, Bitwarden-compatible)
        └── Any other service
  └── Tailscale           (VPN — remote access from anywhere)
  └── panel.html          (this dashboard)
```

Serve `panel.html` from:
- A simple Python HTTP server on your LAN
- Tailscale (access from phone / other devices)
- Any web server (nginx, Caddy, etc.)

---

## 🔄 Resetting

To reset security (TOTP, PIN, biometric) without losing configuration:
1. Open browser DevTools → Application → Local Storage
2. Delete the key `psp_state_v1`
3. Reload the page — setup wizard starts again

To reset everything (including configuration):
1. Clear `psp_state_v1` and `psp_config_v1` from Local Storage
2. Reload — configuration wizard starts from scratch

---

## 🌍 Adding a language

Edit the `LANG` object in `panel.html` and add a new key (e.g. `'de'` for German) following the same structure as `en` and `it`. Then add the option to the `<select id="cfg-lang">` in the config wizard.

---

## 🤝 Contributing

Pull requests are welcome! Ideas for contributions:
- Additional languages
- Light theme option
- More service templates
- Backup / export of configuration

---

## 📄 License

MIT — see [LICENSE](LICENSE)

---

> Built with ❤️ for people who want **free, private, self-hosted** infrastructure.
