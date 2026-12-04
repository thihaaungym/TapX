## Deployment & Configuration Guide

### 1. Cloudflare KV Setup (Live Daily Price Board & Private Analytics)

`TapX` uses **Cloudflare Workers KV** to store live daily prices, 7-day price history, private analytics, and admin login rate limits.

1. **Create a KV Namespace**
   - Open **Cloudflare Dashboard → Storage & Databases → Workers KV**.
   - Click **Create a namespace**, enter a name (e.g. `TAPX_NOTE_KV`), and click **Add**.

2. **Bind KV to Your Project**
   - **For Cloudflare Pages (`_worker.js`):**
     - Go to **Workers & Pages → Your Pages Project → Settings → Bindings → Add → KV namespace**.
     - Set **Variable name** to **`NOTE_KV`** *(must match exactly, case-sensitive)*.
     - Select your created namespace (`TAPX_NOTE_KV`) and save *(configure for both **Production** and **Preview** if needed)*.
   - **For Cloudflare Workers:**
     - Go to **Workers & Pages → Your Worker → Settings → Bindings → Add → KV namespace**.
     - Set **Variable name** to **`NOTE_KV`** and select your namespace.

3. **Add Encrypted Admin Password Secret (Required)**
   - Go to **Settings → Variables and Secrets → Add**.
   - Type: **Secret** (Encrypted)
   - Variable name: **`ADMIN_PASSWORD`** *(must match exactly)*
   - Value: Enter a strong password, then click **Save and Deploy**.
   - > **Note:** Admin endpoints are fail-closed — without `ADMIN_PASSWORD`, unlocking analytics or saving notes returns `503`.

4. **Auto-Managed KV Keys (No Manual Creation Needed)**

   | KV Key | Purpose | Managed By |
   | :--- | :--- | :--- |
   | `note_data` | Live Daily Price / Note title, content, `updatedAt`, price deltas & 7-day history | `POST /api/note` |
   | `card_stats` | Private 7-metric analytics (`totalVisits`, `todayVisits`, `payQr`, `contactSave`, `mapDir`, `callTap`, `socialTap`) | `GET /` & `POST /api/track` |
   | `rl_admin_<ip>` | Temporary IP brute-force lockout counter (5 failed attempts → 10 min TTL) | `POST /api/note` & `POST /api/admin/stats` |

---

### 2. Cloudflare R2 Setup (Media & QR Image Hosting)

`TapX` loads all images directly from a **Cloudflare R2 Public URL** (`r2.dev` or a Custom Domain) via HTTPS — **no R2 Worker Binding is required**. For security, `/api/download-qr` automatically allowlists only the exact HTTPS image URLs defined inside `CONFIG`.

1. **Create an R2 Bucket**
   - Go to **Cloudflare Dashboard → R2 Object Storage → Create bucket**.
   - Enter a bucket name (e.g. `tapx-media`) and click **Create bucket**.

2. **Enable Public Access**
   - Open your bucket → **Settings → Public Access**.
   - Enable **R2.dev subdomain** *(gives you `https://pub-xxxxxxxx.r2.dev`)* **OR** connect a **Custom Domain** *(e.g. `https://cdn.yourdomain.com`, recommended for production)*.

3. **Upload Your Images**
   - Go to the **Objects** tab → click **Upload** and upload your images using the exact filenames listed in the table below *(lowercase filenames recommended)*.

4. **Connect R2 URLs in `_worker.js`**
   - Open `_worker.js`, locate `const CONFIG = { ... }` at the top, and replace the URLs with your own R2 Public URL:
   ```js
   coverImg: "https://pub-YOUR_ID.r2.dev/background.jpg",
   coverLogoImg: "https://pub-YOUR_ID.r2.dev/nl-oil-logo.png",
   avatarImg: "https://pub-YOUR_ID.r2.dev/logo.png",
   mapImg: "https://pub-YOUR_ID.r2.dev/map.jpg",
   ```
   - Leave any unused payment/bank `qr` field as `""` to auto-hide its QR button cleanly.
   - Re-deploy (`Commit` on GitHub for Pages, or **Deploy** in Workers Editor) and refresh twice so the Service Worker updates.

---

### 3. R2 Image Filenames & Specifications

#### A. Branding, Cover, Avatar & Map

| R2 Filename | `CONFIG` Field | Purpose / Display Location | Recommended Format & Size | Status |
| :--- | :--- | :--- | :--- | :--- |
| `nl-oil-logo.png` | `CONFIG.coverLogoImg` | Top Cover Banner brand logo (auto-adapts to all 4 Light/Dark themes) | Transparent **PNG** (`1280×380 px`) | Optional *(falls back to `coverImg` if `""`)* |
| `background.jpg` | `CONFIG.coverImg` | Social share preview (`og:image`) & fallback photo cover banner | **JPG / WebP** (`1200×630 px`, 16:9) | Required |
| `background-dark.jpg` | `CONFIG.coverImgDark` | Dark-theme photo cover banner *(used only when `coverLogoImg` is `""`)* | **JPG / WebP** (`1200×630 px`, 16:9) | Optional (`""` by default) |
| `logo.png` | `CONFIG.avatarImg` | Profile squircle avatar, mini header & QR center badge (proxied via `/api/avatar`) | **PNG / JPG** (`512×512 px`, 1:1) | Required |
| `map.jpg` | `CONFIG.mapImg` | Map Tab hero card & `/go/map` bridge page background preview | **JPG / WebP** (`1200×600 px`, 2:1) | Required |
| `app-icon.png` | `CONFIG.appIcon` | Custom PWA Home Screen & Favicon icon | **PNG** (`512×512 px`, 1:1) | Optional *(uses built-in TapX icon if `""`)* |

#### B. Digital Wallet QR Images (`#pay` Tab)

| R2 Filename | `CONFIG` Field | Wallet Name | Recommended Format & Size | Status |
| :--- | :--- | :--- | :--- | :--- |
| `kpay.jpg` | `CONFIG.payments.kpay.qr` | **KBZPay** | **JPG / PNG** (`800×800 px`, 1:1) | Auto-hides if `""` |
| `wavepay.jpg` | `CONFIG.payments.wave.qr` | **WavePay** | **JPG / PNG** (`800×800 px`, 1:1) | Auto-hides if `""` |
| `ayapay.jpg` | `CONFIG.payments.aya.qr` | **AYA Pay** | **JPG / PNG** (`800×800 px`, 1:1) | Auto-hides if `""` |
| `uabpay.jpg` | `CONFIG.payments.uab.qr` | **UAB Pay** | **JPG / PNG** (`800×800 px`, 1:1) | Auto-hides if `""` |
| `cbpay.jpg` | `CONFIG.payments.cb.qr` | **CB Pay** | **JPG / PNG** (`800×800 px`, 1:1) | Auto-hides if `""` |

#### C. Bank Account QR Images (`#bank` Tab)

| R2 Filename | `CONFIG` Field (`banks` key) | Bank Name | Recommended Format & Size | Status |
| :--- | :--- | :--- | :--- | :--- |
| `cbbank.jpg` | `cb_bank` → `qr` | **CB Bank** | **JPG / PNG** (`800×800 px`, 1:1) | Auto-hides QR button if `""` |
| `yomabank.jpg` | `yoma_bank` → `qr` | **Yoma Bank** | **JPG / PNG** (`800×800 px`, 1:1) | Auto-hides QR button if `""` |
| `uabbank.jpg` | `uab_bank` → `qr` | **UAB Bank** | **JPG / PNG** (`800×800 px`, 1:1) | Currently `""` *(upload & add URL to show `Scan QR`)* |

> **Tip:** All QR images should be cropped cleanly around the QR border (square `1:1`, under `500 KB` each) for fastest loading and crisp rendering inside the QR Poster Studio.
