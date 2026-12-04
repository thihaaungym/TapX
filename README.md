<p align="center">
  <img src="./banner.jpg" width="100%" alt="TapX Banner" />
</p>

<h1 align="center">TapX — Digital Business Card PWA</h1>

<p align="center">
  Single-file, zero-dependency Cloudflare Workers Digital Business Card PWA with 4 editorial themes, live KV daily price board, fuel calculator, QR poster generator, Myanmar wallets &amp; bank cards, and private admin analytics.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cloudflare-Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/Zero_Dependencies-Single_File-2563EB?style=for-the-badge" alt="Single File" />
  <img src="https://img.shields.io/badge/PWA-Ready-10B981?style=for-the-badge" alt="PWA Ready" />
  <img src="https://img.shields.io/badge/License-All_Rights_Reserved-DC2626?style=for-the-badge" alt="All Rights Reserved" />
</p>

---

## Key Features

- **4-Theme Editorial Design System** — 2 Light themes (*French Blue*, *Smoky Lavender*) & 2 Dark themes (*Lavender Noir*, *Aurelia Plum*) with `?theme=` URL synchronization across main and bridge pages.
- **Map & Live Daily Price Board (`#map`)** — GPS preview card, Google Maps directions, one-tap address copy, Cloudflare KV live editable board with auto `▲/▼` price deltas, **Fuel Calculator** (`Ks ↔ Liters ↔ Gallons`, `1 Gal = 4.546 L`), **7-Day Price Trend** SVG chart, and Daily Price Poster export.
- **Myanmar Digital Wallets (`#pay`)** — KBZPay, WavePay, AYA Pay, UAB Pay, and CB Pay cards with vector SVG logos, QR modal, privacy-masked number copy, and shareable `/go/pay/:key` pages.
- **Bank Transfer Cards (`#bank`)** — CB Bank, Yoma Bank, UAB Bank (plus KBZ & AYA support) with 4-digit spaced display, clean digits-only copy, full bank info copy, and `/go/bank/:key` bridge pages.
- **Direct Call & Smart Social Deep-Links (`#call`, `#social`)** — MPT, ATOM, Mytel, U9 (auto-hide empty entries), plus Viber, Telegram, Messenger (iOS `fb-messenger://` & Android `intent://` deep-linking), TikTok, and Facebook Profile.
- **QR & Poster Studio** — Generates branded posters (4 themes + Plain QR / Clean White) with live avatar sync, direct PNG download, and Web Share Files API support.
- **Full PWA & Cross-Platform Support** — Built-in `192×192` & `512×512` PNG icons, `manifest.json`, Network-First Service Worker, vCard download (`/api/vcard`), and responsive layouts for Android, iOS, iPad, foldables, macOS, and Windows.
- **Hardened Security & Private Analytics** — Fail-closed `ADMIN_PASSWORD` with constant-time SHA-256 verification, IP brute-force rate limiting, same-origin CSRF checks, strict CSP/HSTS headers, exact URL allowlist SSRF guard on `/api/download-qr`, and password-protected 7-metric analytics (`Total Views`, `Today`, `Pay & Bank`, `Contacts`, `Directions`, `Calls`, `Socials`).

---

## Project Structure

```text
TapX/
├── _worker.js      # Single-file Cloudflare Worker / Pages Advanced Mode script
├── banner.jpg      # Repository banner image
├── LICENSE         # All Rights Reserved copyright notice
└── README.md       # Project documentation
```

---

## Deployment Guide (Cloudflare Pages / Workers)

1. **Create a Cloudflare KV Namespace**
   - Go to **Cloudflare Dashboard → Storage & Databases → KV** and create a namespace (e.g. `TAPX_NOTE_KV`).

2. **Deploy `_worker.js`**
   - **Cloudflare Pages:** Connect this GitHub repository (no build command needed, output directory `/`) so `_worker.js` runs automatically in Advanced Mode.
   - **Cloudflare Workers:** Create a new Worker and paste `_worker.js` directly into the dashboard editor, then click **Deploy**.

3. **Bind KV & Set Admin Secret**
   - **Settings → Bindings → Add KV Namespace:**
     - Variable name: `NOTE_KV`
     - Namespace: select your created KV namespace
   - **Settings → Variables and Secrets → Add Secret:**
     - Variable name: `ADMIN_PASSWORD`
     - Value: your strong admin password *(encrypted secret)*

4. **Upload Media to Cloudflare R2**
   - Upload your cover logo, avatar, map preview, and payment/bank QR images to a public R2 bucket, then update the URLs inside `const CONFIG = { ... }` at the top of `_worker.js`.

---

## Built-in Routes

| Route | Description |
| :--- | :--- |
| `/` | Main Digital Business Card PWA |
| `/go/note` & `/go/price` | Standalone live daily price / note page |
| `/go/map` | Standalone GPS location & directions page |
| `/go/pay/:key` | Standalone digital wallet QR page (`kpay`, `wave`, `aya`, `uab`, `cb`) |
| `/go/bank/:key` | Standalone bank transfer info & QR page |
| `/go/call/:key` | Standalone operator call page (`mpt`, `atom`, `mytel`, `u9`) |
| `/go/social/:key` | Standalone social deep-link page (`viber`, `telegram`, `messenger`, `tiktok`, `facebook`) |
| `/api/vcard` | Server-side `.vcf` contact card download |
| `/manifest.json` & `/sw.js` | PWA manifest and offline-capable service worker |

---

## License

Copyright © 2026 **THIHA AUNG (Yone Man)**. All Rights Reserved.

See the [`LICENSE`](./LICENSE) file for full terms. Unauthorized copying, modification, redistribution, or commercial use without prior written permission is strictly prohibited.
