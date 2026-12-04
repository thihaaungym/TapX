<p align="center">
  <img src="./banner.jpg" width="100%" alt="TapX Banner" />
</p>

<h1 align="center">TapX — Digital Business Card PWA</h1>

<p align="center">
  Cloudflare Workers ဖြင့် တည်ဆောက်ထားသော ဖိုင်တစ်ဖိုင်တည်း (Single-File, Zero-Dependency) ဒစ်ဂျစ်တယ်လုပ်ငန်းကတ် Web App (PWA) — Editorial Theme ၄ မျိုး၊ Live KV နေ့စဉ်ဈေးနှုန်းဘုတ်၊ စက်သုံးဆီတွက်စက်၊ QR Poster ထုတ်စက်၊ မြန်မာငွေလွှဲ Wallet &amp; ဘဏ်ကတ်များနှင့် Private Admin Analytics တို့ အပြည့်အစုံ ပါဝင်ပါသည်။
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cloudflare-Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/Zero_Dependencies-Single_File-2563EB?style=for-the-badge" alt="Single File" />
  <img src="https://img.shields.io/badge/PWA-Ready-10B981?style=for-the-badge" alt="PWA Ready" />
  <img src="https://img.shields.io/badge/License-All_Rights_Reserved-DC2626?style=for-the-badge" alt="All Rights Reserved" />
</p>

---

## အဓိက ပါဝင်သည့် လုပ်ဆောင်ချက်များ (Key Features)

- **Editorial Theme ၄ မျိုး (4-Theme Design System)** — Light Theme ၂ မျိုး (*French Blue*, *Smoky Lavender*) နှင့် Dark Theme ၂ မျိုး (*Lavender Noir*, *Aurelia Plum*) ပါဝင်ပြီး `?theme=` Link Parameter ဖြင့် Main Page နှင့် Bridge Page အားလုံး Theme တစ်သားတည်း လိုက်ပြောင်းပေးသည်။
- **မြေပုံနှင့် Live နေ့စဉ်ဈေးနှုန်းဘုတ် (`#map`)** — GPS မြေပုံ Preview၊ Google Maps လမ်းညွှန်၊ တစ်ချက်နှိပ် လိပ်စာကူးစနစ်၊ Cloudflare KV မှ တိုက်ရိုက်ပြင်ဆင်နိုင်သော နေ့စဉ်ဈေးနှုန်းဘုတ် (Auto `▲/▼` ဈေးအတက်အကျတွက်စနစ်)၊ **စက်သုံးဆီတွက်စက်** (`Ks ↔ Liters ↔ Gallons` • `1 Gal = 4.546 L`)၊ **၇ ရက်စာ ဈေးနှုန်းမှတ်တမ်း SVG Chart** နှင့် Daily Price Poster ထုတ်စနစ် ပါဝင်သည်။
- **မြန်မာ Digital Wallet ငွေလွှဲကတ်များ (`#pay`)** — KBZPay၊ WavePay၊ AYA Pay၊ UAB Pay နှင့် CB Pay တို့၏ Official Vector SVG Logo များ၊ Tap-to-Scan QR Modal၊ ဖုန်းနံပါတ်ဖုံးကွယ်ကူးယူစနစ် (`hidePhoneNumber`) နှင့် သီးသန့် Share နိုင်သော `/go/pay/:key` စာမျက်နှာများ ပါဝင်သည်။
- **ဘဏ်အကောင့် ငွေလွှဲကတ်များ (`#bank`)** — CB Bank၊ Yoma Bank၊ UAB Bank *(KBZ နှင့် AYA ပါ ထပ်ထည့်နိုင်)* တို့၏ အကောင့်နံပါတ်ကို ဖတ်ရလွယ်အောင် ဂဏန်း ၄ လုံးခြားပြသပေးပြီး Copy နှိပ်ချိန်တွင် Banking App ထဲ တိုက်ရိုက် Paste ချနိုင်ရန် ဂဏန်းသီးသန့် (Digits Only) ကူးပေးသည်။ အချက်အလက်အပြည့်အစုံ Copy နှင့် `/go/bank/:key` Link ပါဝင်သည်။
- **တိုက်ရိုက်ဖုန်းခေါ်ဆိုမှုနှင့် Social Deep-Links (`#call`, `#social`)** — MPT၊ ATOM၊ Mytel၊ U9 *(နံပါတ်အလွတ်ထားပါက အလိုအလျောက်ဖျောက်ပေးသည်)* နှင့် Viber၊ Telegram၊ Messenger *(iPhone `fb-messenger://` နှင့် Android `intent://` တိုက်ရိုက်ချိတ်ဆက်မှု)*၊ TikTok၊ Facebook Profile တို့ ပါဝင်သည်။
- **QR နှင့် Poster Studio** — Theme ၄ မျိုး + Plain QR / Clean White ရွေးချယ်၍ Live Avatar ပါသော QR Poster နှင့် Daily Price Poster များကို PNG အဖြစ် တိုက်ရိုက် Save / Share လုပ်နိုင်သည်။
- **Cross-Platform PWA Support** — Built-in `192×192` နှင့် `512×512` PNG Icon များ၊ `manifest.json`၊ Network-First Service Worker၊ Server-Side vCard (`.vcf`) နှင့် Android၊ iOS၊ iPad၊ Tablet၊ ခေါက်ဖုန်း၊ macOS၊ Windows PC အားလုံးအတွက် Responsive Layout အပြည့်အစုံ ပါဝင်သည်။
- **လုံခြုံရေးနှင့် Private Analytics** — `ADMIN_PASSWORD` Secret (Constant-Time SHA-256 စစ်ဆေးမှု)၊ IP Brute-Force ကာကွယ်စနစ် (၅ ကြိမ်မှားလျှင် ၁၀ မိနစ် ပိတ်ထားခြင်း)၊ Same-Origin CSRF Check၊ Strict CSP/HSTS Header၊ `/api/download-qr` Exact URL Allowlist SSRF Guard နှင့် Password ဖွင့်မှ မြင်ရသော 7-Metric Analytics (`Total Views`, `Today`, `Pay & Bank`, `Contacts`, `Directions`, `Calls`, `Socials`) ပါဝင်သည်။

---

## ဖိုင်ဖွဲ့စည်းပုံ (Project Structure)

```text
TapX/
├── _worker.js      # Cloudflare Workers / Pages Advanced Mode ပင်မဖိုင် (Single-File)
├── banner.jpg      # GitHub Repository Banner ပုံ
├── LICENSE         # မူပိုင်ခွင့်အပြည့် (All Rights Reserved) လိုင်စင်ဖိုင်
└── README.md       # ပရောဂျက် အသေးစိတ်လမ်းညွှန်
```

---

## Deploy တင်နည်းနှင့် ချိတ်ဆက်နည်း အသေးစိတ်

### ၁။ Cloudflare KV ချိတ်ဆက်နည်း (Live နေ့စဉ်ဈေးနှုန်းဘုတ်နှင့် Private Analytics အတွက်)

`TapX` သည် နေ့စဉ်ဈေးနှုန်းများ၊ ၇ ရက်စာ ဈေးနှုန်းမှတ်တမ်း၊ ဝင်ရောက်ကြည့်ရှုမှု စာရင်း (Private Analytics) နှင့် Admin Login Rate Limit တို့ကို သိမ်းဆည်းရန် **Cloudflare Workers KV** ကို အသုံးပြုပါသည်။

1. **KV Namespace အသစ် ဖန်တီးခြင်း**
   - **Cloudflare Dashboard → Storage & Databases → Workers KV** သို့ ဝင်ပါ။
   - **Create a namespace** ကို နှိပ်ပြီး အမည်တစ်ခု (ဥပမာ — `TAPX_NOTE_KV`) ပေးကာ **Add** နှိပ်ပါ။

2. **KV ကို Project နှင့် ချိတ်ဆက်ခြင်း (Binding)**
   - **Cloudflare Pages (`_worker.js`) သုံးပါက —**
     - **Workers & Pages → မိမိ Pages Project → Settings → Bindings → Add → KV namespace** သို့ သွားပါ။
     - **Variable name** တွင် **`NOTE_KV`** ဟု စာလုံးအကြီးအတိုင်း အတိအကျ ရိုက်ထည့်ပါ။
     - ဖန်တီးထားသော Namespace (`TAPX_NOTE_KV`) ကို ရွေးပြီး Save နှိပ်ပါ *(Production နှင့် Preview နှစ်ခုလုံးအတွက် ချိတ်ထားနိုင်သည်)*။
   - **Cloudflare Workers သုံးပါက —**
     - **Workers & Pages → မိမိ Worker → Settings → Bindings → Add → KV namespace** တွင် **Variable name** ကို **`NOTE_KV`** ဟု ထည့်၍ Namespace ရွေးချိတ်ပါ။

3. **Admin Password Secret ထည့်သွင်းခြင်း (မဖြစ်မနေ လိုအပ်သည်)**
   - **Settings → Variables and Secrets → Add** ကို နှိပ်ပါ။
   - Type — **Secret** *(Encrypted)* ကို ရွေးပါ။
   - Variable name — **`ADMIN_PASSWORD`** ဟု အတိအကျ ရိုက်ထည့်ပါ။
   - Value — မိမိအသုံးပြုမည့် ခိုင်မာသော Admin Password ကို ထည့်ပြီး **Save and Deploy** နှိပ်ပါ။
   - > **သတိပြုရန်:** လုံခြုံရေးအရ Fail-Closed စနစ် ထည့်ထားသဖြင့် `ADMIN_PASSWORD` Secret မထည့်ရသေးပါက Admin Panel မှ Analytics ဖွင့်ခြင်းနှင့် Note Save လုပ်ခြင်းတို့တွင် `503` Error ပြနေပါမည်။

4. **KV ထဲတွင် အလိုအလျောက် တည်ဆောက်သိမ်းဆည်းမည့် Key များ (ကိုယ်တိုင် ဖန်တီးရန် မလိုပါ)**

   | KV Key | သိမ်းဆည်းသည့် အချက်အလက် | စီမံသည့် Endpoint |
   | :--- | :--- | :--- |
   | `note_data` | နေ့စဉ်ဈေးနှုန်း / Note ခေါင်းစဉ်၊ စာသား၊ ပြင်ဆင်ချိန် (`updatedAt`)၊ ဈေးအတက်အကျ Delta နှင့် ၇ ရက်စာ မှတ်တမ်း | `POST /api/note` |
   | `card_stats` | Private 7-Metric Analytics (`totalVisits`, `todayVisits`, `payQr`, `contactSave`, `mapDir`, `callTap`, `socialTap`) | `GET /` & `POST /api/track` |
   | `rl_admin_<ip>` | Admin Password မှားရိုက်မှု ကာကွယ်သည့် ယာယီ IP Lockout Counter (၅ ကြိမ်မှား → ၁၀ မိနစ် TTL) | `POST /api/note` & `POST /api/admin/stats` |

---

### ၂။ Cloudflare R2 ချိတ်ဆက်နည်း (Logo၊ Map နှင့် QR ပုံများ တင်ရန်)

`TapX` သည် ပုံအားလုံးကို **Cloudflare R2 Public URL** (`r2.dev` သို့မဟုတ် Custom Domain) မှ HTTPS ဖြင့် တိုက်ရိုက်ဖတ်ယူသဖြင့် **R2 Worker Binding သီးသန့်ချိတ်ရန် မလိုအပ်ပါ**။ လုံခြုံရေးအရ `/api/download-qr` Proxy သည် `_worker.js` ၏ `CONFIG` ထဲတွင် ထည့်ထားသော HTTPS Image URL များကိုသာ တိတိကျကျ ခွင့်ပြု (Exact Allowlist) ပေးထားပါသည်။

1. **R2 Bucket အသစ် ဖန်တီးခြင်း**
   - **Cloudflare Dashboard → R2 Object Storage → Create bucket** သို့ သွားပါ။
   - Bucket အမည်တစ်ခု (ဥပမာ — `tapx-media`) ပေးပြီး **Create bucket** နှိပ်ပါ။

2. **Public Access ဖွင့်ခြင်း**
   - ဖန်တီးထားသော Bucket ထဲဝင်ပြီး **Settings → Public Access** သို့ သွားပါ။
   - **R2.dev subdomain** ကို ဖွင့်ပါ *(ဥပမာ — `https://pub-xxxxxxxx.r2.dev` ရလာမည်)* **သို့မဟုတ်** မိမိ Custom Domain *(ဥပမာ — `https://cdn.yourdomain.com`)* ကို ချိတ်ဆက်ပါ။

3. **ပုံဖိုင်များ Upload တင်ခြင်း**
   - Bucket ၏ **Objects** Tab တွင် **Upload** နှိပ်ကာ အောက်ပါဇယားရှိ ဖိုင်အမည်များအတိုင်း *(စာလုံးအသေးဖြင့် တင်ရန် အကြံပြု)* Upload တင်ပါ။

4. **`_worker.js` ထဲရှိ `CONFIG` တွင် R2 URL များ ပြောင်းထည့်ခြင်း**
   - `_worker.js` ထိပ်ဆုံးရှိ `const CONFIG = { ... }` အပိုင်းတွင် မိမိ R2 Public URL များကို အစားထိုးဖြည့်ပါ —
   ```js
   coverImg: "https://pub-YOUR_ID.r2.dev/background.jpg",
   coverLogoImg: "https://pub-YOUR_ID.r2.dev/nl-oil-logo.png",
   avatarImg: "https://pub-YOUR_ID.r2.dev/logo.png",
   mapImg: "https://pub-YOUR_ID.r2.dev/map.jpg",
   ```
   - မသုံးသည့် Wallet သို့မဟုတ် Bank QR ရှိပါက `""` အလွတ်ထားရုံဖြင့် UI ပေါ်မှ အလိုအလျောက် ဖျောက်ပေးပါမည်။
   - ပြင်ဆင်ပြီးပါက Deploy ပြန်တင်ပြီး Service Worker Cache အသစ်ဝင်စေရန် Browser တွင် ၂ ကြိမ် Refresh လုပ်ပါ။

---

### ၃။ Cloudflare Pages / Workers ပေါ်သို့ Deploy တင်နည်း

- **Cloudflare Pages (GitHub မှ Auto-Deploy — အကြံပြု):**
  1. **Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git** တွင် ဤ GitHub Repository ကို ရွေးပါ။
  2. **Build command** ကို အလွတ်ထားပြီး **Build output directory** ကို `/` ထားကာ **Save and Deploy** နှိပ်ပါ (`_worker.js` ကို Advanced Mode ဖြင့် အလိုအလျောက် Run ပေးမည်)။
  3. အထက်ပါ အဆင့် (၁) အတိုင်း `NOTE_KV` Binding နှင့် `ADMIN_PASSWORD` Secret ကို ထည့်ပြီး **Retry deployment** လုပ်ပါ။
- **Cloudflare Workers (Dashboard Editor မှ တိုက်ရိုက်တင်နည်း):**
  1. **Workers & Pages → Create Worker** နှိပ်ပြီး **Edit code** ထဲတွင် `_worker.js` ကုဒ်တစ်ခုလုံးကို Paste ချ၍ **Deploy** နှိပ်ပါ။
  2. Worker Settings တွင် `NOTE_KV` Binding နှင့် `ADMIN_PASSWORD` Secret ကို ချိတ်ဆက်ပေးပါ။

---

## R2 ပုံဖိုင်အမည်များနှင့် အရွယ်အစား အသေးစိတ်ဇယား

### (က) Brand Logo၊ Cover Banner၊ Avatar နှင့် Map ပုံများ

| R2 ဖိုင်အမည် | `_worker.js` (`CONFIG`) နေရာ | အသုံးပြုသည့် နေရာ | အကြံပြု Format နှင့် အရွယ်အစား | အခြေအနေ |
| :--- | :--- | :--- | :--- | :--- |
| `nl-oil-logo.png` | `CONFIG.coverLogoImg` | ထိပ်ဆုံး Cover Banner ပေါ်တွင် ပြသမည့် Logo (Light/Dark ၄ မျိုးလုံး အလိုအလျောက် လိုက်ဖက်သည်) | နောက်ခံပွင့် **PNG** (`1280×380 px`) | စိတ်ကြိုက် *(အလွတ် `""` ထားပါက `coverImg` ပြမည်)* |
| `background.jpg` | `CONFIG.coverImg` | Social Share Preview (`og:image`) နှင့် Fallback ဓာတ်ပုံ Cover Banner | **JPG / WebP** (`1200×630 px`, 16:9) | မဖြစ်မနေ လိုအပ် |
| `background-dark.jpg` | `CONFIG.coverImgDark` | Dark Theme ဓာတ်ပုံ Cover Banner *(`coverLogoImg` အလွတ်ထားချိန်မှသာ သုံးမည်)* | **JPG / WebP** (`1200×630 px`, 16:9) | စိတ်ကြိုက် *(မူလ `""`)* |
| `logo.png` | `CONFIG.avatarImg` | Profile Squircle ပုံ၊ Mini Header နှင့် QR အလယ် Badge (`/api/avatar` မှတစ်ဆင့် Cache ဖတ်သည်) | **PNG / JPG** (`512×512 px`, 1:1) | မဖြစ်မနေ လိုအပ် |
| `map.jpg` | `CONFIG.mapImg` | Map Tab မြေပုံကတ်နှင့် `/go/map` Bridge Page နောက်ခံပုံ | **JPG / WebP** (`1200×600 px`, 2:1) | မဖြစ်မနေ လိုအပ် |
| `app-icon.png` | `CONFIG.appIcon` | ဖုန်း Home Screen PWA Icon နှင့် Browser Favicon | **PNG** (`512×512 px`, 1:1) | စိတ်ကြိုက် *(အလွတ် `""` ထားပါက Built-in TapX Icon သုံးမည်)* |

### (ခ) Digital Wallet ငွေလွှဲ QR ပုံများ (`#pay` Tab)

| R2 ဖိုင်အမည် | `_worker.js` (`CONFIG`) နေရာ | Wallet အမည် | အကြံပြု Format နှင့် အရွယ်အစား | အခြေအနေ |
| :--- | :--- | :--- | :--- | :--- |
| `kpay.jpg` | `CONFIG.payments.kpay.qr` | **KBZPay** | **JPG / PNG** (`800×800 px`, 1:1) | `""` ထားပါက အလိုအလျောက်ဖျောက် |
| `wavepay.jpg` | `CONFIG.payments.wave.qr` | **WavePay** | **JPG / PNG** (`800×800 px`, 1:1) | `""` ထားပါက အလိုအလျောက်ဖျောက် |
| `ayapay.jpg` | `CONFIG.payments.aya.qr` | **AYA Pay** | **JPG / PNG** (`800×800 px`, 1:1) | `""` ထားပါက အလိုအလျောက်ဖျောက် |
| `uabpay.jpg` | `CONFIG.payments.uab.qr` | **UAB Pay** | **JPG / PNG** (`800×800 px`, 1:1) | `""` ထားပါက အလိုအလျောက်ဖျောက် |
| `cbpay.jpg` | `CONFIG.payments.cb.qr` | **CB Pay** | **JPG / PNG** (`800×800 px`, 1:1) | `""` ထားပါက အလိုအလျောက်ဖျောက် |

### (ဂ) ဘဏ်အကောင့် ငွေလွှဲ QR ပုံများ (`#bank` Tab)

| R2 ဖိုင်အမည် | `CONFIG.banks` (`key`) | ဘဏ်အမည် | အကြံပြု Format နှင့် အရွယ်အစား | အခြေအနေ |
| :--- | :--- | :--- | :--- | :--- |
| `cbbank.jpg` | `cb_bank` → `qr` | **CB Bank** | **JPG / PNG** (`800×800 px`, 1:1) | `""` ထားပါက Scan QR ခလုတ်ဖျောက် |
| `yomabank.jpg` | `yoma_bank` → `qr` | **Yoma Bank** | **JPG / PNG** (`800×800 px`, 1:1) | `""` ထားပါက Scan QR ခလုတ်ဖျောက် |
| `uabbank.jpg` | `uab_bank` → `qr` | **UAB Bank** | **JPG / PNG** (`800×800 px`, 1:1) | လက်ရှိ `""` *(R2 တင်ပြီး URL ဖြည့်ပါက Scan QR ပေါ်လာမည်)* |

> **အကြံပြုချက်:** QR ပုံများအားလုံးကို ဘေးသားအပိုမပါဘဲ စတုရန်း (`1:1`) သပ်သပ်ရပ်ရပ် Crop ဖြတ်ထားပြီး ဖိုင်ဆိုဒ် `500 KB` အောက် ထားပါက ဖုန်းတွင် အမြန်ဆုံး Loading တက်ပြီး QR Poster ထဲတွင်လည်း ကြည်လင်ပြတ်သားစွာ ပေါ်ပါမည်။

---

## ပါဝင်သည့် လင့်ခ်လမ်းကြောင်းများ (Built-in Routes)

| Route | လုပ်ဆောင်ချက် |
| :--- | :--- |
| `/` | ပင်မ Digital Business Card PWA စာမျက်နှာ |
| `/go/note` & `/go/price` | သီးသန့် Share နိုင်သော Live နေ့စဉ်ဈေးနှုန်း / မှတ်စု စာမျက်နှာ |
| `/go/map` | သီးသန့် GPS တည်နေရာနှင့် Google Maps လမ်းညွှန် စာမျက်နှာ |
| `/go/pay/:key` | သီးသန့် Digital Wallet QR စာမျက်နှာ (`kpay`, `wave`, `aya`, `uab`, `cb`) |
| `/go/bank/:key` | သီးသန့် ဘဏ်အကောင့်အချက်အလက်နှင့် QR စာမျက်နှာ |
| `/go/call/:key` | သီးသန့် ဖုန်းခေါ်ဆိုရန် စာမျက်နှာ (`mpt`, `atom`, `mytel`, `u9`) |
| `/go/social/:key` | သီးသန့် Social App တိုက်ရိုက်ဖွင့်ရန် စာမျက်နှာ (`viber`, `telegram`, `messenger`, `tiktok`, `facebook`) |
| `/api/vcard` | ဖုန်း Contact ထဲ တိုက်ရိုက်သိမ်းနိုင်သော `.vcf` ဖိုင် Download |
| `/manifest.json` & `/sw.js` | PWA Manifest နှင့် Offline Support Service Worker |

---

## မူပိုင်ခွင့်နှင့် လိုင်စင် (License)

မူပိုင်ခွင့် © 2026 **THIHA AUNG (Yone Man)** — မူပိုင်ခွင့်အားလုံးကို သီးသန့်ထိန်းသိမ်းထားသည် (**All Rights Reserved**)။

မူပိုင်ရှင်၏ ကြိုတင်စာဖြင့် ခွင့်ပြုချက်မရှိဘဲ ဤဆော့ဖ်ဝဲ၊ Source Code၊ ဒီဇိုင်းနှင့် တွဲဖက်ဖိုင်များ၏ မည်သည့်အစိတ်အပိုင်းကိုမျှ ကူးယူခြင်း၊ ပြင်ဆင်ခြင်း၊ ပြန်လည်ဖြန့်ဝေခြင်း၊ Deploy တင်ခြင်း သို့မဟုတ် ကိုယ်ပိုင်/စီးပွားရေးလုပ်ငန်းအတွက် အသုံးပြုခြင်းကို တင်းကျပ်စွာ တားမြစ်ထားပါသည်။ အသေးစိတ်စည်းကမ်းချက်များကို [`LICENSE`](./LICENSE) ဖိုင်တွင် ကြည့်ရှုပါ။
