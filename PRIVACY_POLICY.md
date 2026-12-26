# Privacy Policy — Diecast Vault for Cars & Planes

**Application:** Diecast Vault for Cars & Planes (`com.murdstudios.diecastvault`)
**Public URL:** https://bmg3590.github.io/diecast-vault-legal/PRIVACY_POLICY
**Version:** `1.0.0`
**Developer / Controller:** Brenno Murdocco (Australia)
**Privacy / DPO Contact:** murdstudios+carsapp@gmail.com
**Effective Date:** December 26, 2026
**Last Updated:** December 26, 2026

---

## 1. Overview & Local-First Design

Diecast Vault for Cars & Planes is a **local-first, serverless** native Android app for cataloging Disney·Pixar Cars (1:55 scale) and Planes die-cast collections.

- **No developer-operated servers:** The developer does not operate a backend server or central database.
- **No developer user accounts:** You do not create an account or password with us.
- **No ads, cookies, or tracking:** The app contains **no** advertisements, **no** web cookies, **no** analytics SDKs, **no** crash-reporting trackers, and **no** third-party behavioral profiling.

All collection records live locally on your Android device unless you explicitly choose to use **Gemini Vision AI scanning** (using your own Google API key) or **Google Drive Auto-Sync** (using your own Google account).

---

## 2. Data Inventory (What Data Is Processed)

| Data Category | Examples | Where Stored / Sent | Required? |
| --- | --- | --- | --- |
| **Collection Inventory** | Owned catalog IDs, character/release names, purchase/acquired dates, personal notes, custom vehicle entries, learned barcode-to-item mappings | Local Room SQLite DB (`pixar_diecast_vault.db`); optionally synced to your Google Drive (`Diecast Vault/collection.json`, or legacy `Pixar Diecast Vault/collection.json` if already present) | Core local feature (Drive sync optional) |
| **App Preferences & Consent Flags** | Active franchise tab (Cars / Planes), AI Vision consent flag, sync timestamps & Drive settings | Local DataStore (`vault_prefs`) | Core local feature |
| **Gemini API Key (BYOK)** | Your user-supplied Google AI Studio API key | Encrypted locally via Android Keystore **AES-256-GCM** (`SecureKeyStore.kt`, fail-closed); sent only as an authentication header to Google Gemini API when you trigger a scan/test | Optional (only for AI visual scanning) |
| **Vehicle Photos & Shared Images** | CameraX captures, gallery picks, or images shared via `ACTION_SEND` (`content://` URIs) | Raw CameraX captures are deleted immediately after processing; temporary Share-to-Check cache expires after 1 hour; owned photos remain locally until removed/wiped. When you consent and trigger AI matching, an **EXIF-stripped, resized JPEG (max 1024px)** is sent directly to Google Gemini API | Optional (only for visual scanning/collection photos) |
| **Barcodes** | UPC/EAN strings scanned via ML Kit | Processed **on-device** by ML Kit Barcode Scanning; learned barcode mappings stored locally in Room (and optionally in your Drive backup JSON) | Optional |
| **Google OAuth Token / Drive File ID** | Google Sign-In authorization state and ID of `Diecast Vault/collection.json` | Managed via Google Play Services Auth (`drive.file` scope only) and local DataStore | Optional (only if you connect Google Drive) |
| **Catalog Thumbnails (Opt-In)** | Public die-cast reference images fetched over HTTPS | **OFF by default.** Only downloaded from allowlisted Fandom/Wikia CDNs (`static.wikia.nocookie.net`, `vignette.wikia.nocookie.net`, `worldofcarsdrivein.fandom.com`, `images.wikia.nocookie.net`) if you explicitly enable **Community Wiki Reference Photos** in Settings | Optional (off by default) |

### Data We Never Collect
We do **not** collect your name, email address, phone number, physical address, GPS/location data, EXIF camera metadata (stripped before AI upload), contacts, microphone audio, advertising IDs, payment details, or device telemetry.

---

## 3. Legal Bases (Australia APPs, LGPD Art. 7 & GDPR Art. 6)

Because the developer operates no backend, personal data processing occurs locally on your device or directly between your device and services **you** choose to authorize. Where applicable under **Australia's Privacy Act 1988 (Cth) / Australian Privacy Principles (APPs)**, Brazil's **LGPD** (Law No. 13.709/2018), and the EU/EEA **GDPR** (Regulation (EU) 2016/679), the legal bases are:

| Processing Activity | LGPD Legal Basis | GDPR Legal Basis |
| --- | --- | --- |
| Local collection storage, search, barcode scanning, JSON export/import | Performance of requested app functionality / Execution of contract (Art. 7, V) | Performance of a contract / requested service (Art. 6(1)(b)) |
| Sending a resized, EXIF-stripped photo to **Google Gemini Vision API** (BYOK) | **Explicit, freely given consent** (Art. 7, I) — opt-in dialog before first upload, revocable anytime | **Explicit consent** (Art. 6(1)(a)), revocable anytime |
| Connecting & syncing collection JSON to **Google Drive** (`drive.file`) | **Explicit, freely given consent** (Art. 7, I) — user-initiated OAuth flow, revocable anytime | **Consent** (Art. 6(1)(a)), revocable anytime |
| Fetching public catalog thumbnails from allowlisted Fandom/Wikia CDNs (**opt-in, OFF by default**) | **Explicit consent** (Art. 7, I) — user-enabled toggle in Settings | **Explicit consent** (Art. 6(1)(a)), revocable anytime |
| Security hardening (HTTPS-only, input validation, error redaction, encrypted keystore) | Compliance with security obligations & Legitimate interest (Art. 7, II / IX; Art. 46) | Legal obligation / Legitimate interest in security (Art. 6(1)(c) / (f)) |

---

## 4. Documented Purposes & Data Minimization

Every piece of data is processed strictly for the purpose described:
1. **Collection Management:** Displaying, filtering, searching, and storing your Cars (1:55) and Planes inventory offline.
2. **Barcode Lookup:** Reading boxed UPC/EAN codes locally via ML Kit to prevent duplicate purchases.
3. **Visual Vehicle Identification (Optional):** Sending only a resized, EXIF-stripped JPEG (max 1024px) to Google's Gemini API (`https://generativelanguage.googleapis.com/v1/interactions`) with **`store=false`** so Google is explicitly instructed not to persist the prompt or image server-side.
4. **Cloud Backup (Optional):** Writing only `Diecast Vault/collection.json` (or existing legacy `Pixar Diecast Vault/collection.json`) to your own Google Drive using least-privilege `drive.file` scope (periodic 24-hour WorkManager sync plus on-change auto-sync).
5. **Visual Reference Thumbnails (Opt-In):** When you enable **Community Wiki Reference Photos** in Settings, fetching die-cast reference images solely from four allowlisted HTTPS CDN hosts. While disabled (the default), zero requests are made to Fandom/Wikia CDNs.

**Minimization Measures:**
- EXIF metadata (such as GPS coordinates, camera serial numbers, timestamps) is stripped by decoding, resizing (max 1024px), and re-encoding images to JPEG before any AI upload.
- Android cloud backups and device transfers are **disabled** (`android:allowBackup="false"` and explicit rules in `backup_rules.xml` and `data_extraction_rules.xml`).
- `INTERNET`, `ACCESS_NETWORK_STATE`, and optional `CAMERA` are the only Android permissions requested.
- External `ACTION_SEND` images accept `content://` URIs only with a 20 MB bounded read.

---

## 5. Consent Management (AI Vision & Google Drive)

- **Gemini Vision AI Consent:** Before any vehicle photo is ever transmitted to Google Gemini API, the app displays an explicit in-app **AI Vision Consent** dialog explaining what is sent, that EXIF metadata is stripped, that `store=false` is requested, and that your own API key is used. You may **revoke AI consent at any time** in **Settings**. When revoked, no photos are transmitted to Gemini.
- **Google Drive Sync Consent:** Syncing is completely disabled by default. It activates only after you explicitly tap **Connect Google Drive** and approve the `https://www.googleapis.com/auth/drive.file` OAuth prompt. You may disconnect at any time in **Settings** and/or revoke access via [Google Account Permissions](https://myaccount.google.com/permissions).
- **Camera Permission:** Requested at runtime only when opening the camera scanner. You can revoke it anytime in Android **Settings -> Apps -> Diecast Vault for Cars & Planes -> Permissions**.
- **Community Wiki Reference Photos:** OFF by default. Enable or disable anytime in **Settings -> Privacy, Consent & Your Data**.

---

## 6. No Cookies, No Ads, No Analytics

Diecast Vault for Cars & Planes does **not** use:
- HTTP/WebView cookies or local tracking tokens
- Advertising SDKs or personalized ad profiling
- Third-party analytics, telemetry, session replay, or marketing pixels
- Social login tracking or hidden device fingerprinting

---

## 7. Your Data Subject Rights (LGPD Art. 18 / GDPR Art. 15–22)

Because all personal data is controlled directly on your device (or in your own Google Drive), you can exercise your privacy rights **immediately inside the app** without waiting for a manual ticket:

| Right | How to Exercise in Diecast Vault for Cars & Planes |
| --- | --- |
| **Access & Confirmation** | View all owned items, notes, custom entries, barcodes, and preferences directly inside the app, or run **Settings -> Export Collection JSON**. |
| **Data Portability** | **Settings -> Export Collection JSON** generates a portable, human-readable JSON file via Android's document picker. You can also re-import it anytime with **Import Collection JSON**. |
| **Rectification (Correction)** | Edit vehicle notes, custom entries, and barcode links directly inside the app. |
| **Revocation of Consent** | Revoke **AI Vision consent**, remove your saved Gemini API key, or **Disconnect Google Drive** anytime in **Settings** (or revoke camera permission in Android OS settings). |
| **Erasure (Deletion)** | Run **Settings -> Delete All Local Data** to wipe the Room database, saved photos, cached scans, API key, and DataStore preferences — with an optional prompt to also delete `Diecast Vault/collection.json` (or legacy `Pixar Diecast Vault/collection.json`) from your Google Drive. Uninstalling the app also deletes all local app data. |

For questions or rights requests that cannot be performed directly in-app, contact murdstudios+carsapp@gmail.com.

---

## 8. Retention Schedule

| Data Item | Retention Period | Deletion Mechanism |
| --- | --- | --- |
| **Raw CameraX capture files** | Transient only (seconds) | Automatically deleted immediately after resizing/processing |
| **Share-to-Check temporary scan cache** | Maximum **1 hour TTL** | Automatically pruned on subsequent app/scan runs |
| **Owned vehicle photos (local)** | Until you delete the entry or wipe app data | Removed when item is deleted, via **Delete All Local Data**, or on uninstall |
| **Collection DB (`pixar_diecast_vault.db`) & DataStore (`vault_prefs`)** | Until you delete entries, wipe local data, or uninstall | **Delete All Local Data** or app uninstall |
| **Encrypted Gemini API key** | Until you clear/overwrite it, wipe data, or uninstall | **Settings** key clear / **Delete All Local Data** / app uninstall |
| **Gemini API request payload (remote)** | `store=false` requested on every call | Subject to Google Gemini API terms (zero prompt storage requested by app; abuse-monitoring retention governed by Google's policies) |
| **Google Drive backup (`collection.json`)** | Retained in your Google Drive until you delete it | Optional deletion during **Delete All Local Data**, or manual deletion directly in Google Drive |
| **Cached reference thumbnails (Coil)** | Managed by local HTTP/image cache limits | Cleared via Android **Clear Cache**, **Delete All Local Data**, or uninstall |

---

## 9. Third-Party Subprocessors & External Services

Diecast Vault for Cars & Planes connects directly from your device to the following third-party services only when used. Each operates under its own privacy policy and terms:

| Service / Operator | Purpose | Data Shared | Privacy Policy |
| --- | --- | --- | --- |
| **Google Gemini API** (`generativelanguage.googleapis.com/v1/interactions`) | Optional BYOK visual vehicle identification (`gemini-4-hydrogen`, fallbacks `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite`) | EXIF-stripped JPEG (max 1024px), candidate reference thumbnails/prompts, your API key; `store=false` requested | [Google Privacy Policy](https://policies.google.com/privacy) & [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms) |
| **Google Drive API** (`drive.file` scope) | Optional cloud backup & restore of `Diecast Vault/collection.json` (or legacy `Pixar Diecast Vault/collection.json`) | Your serialized collection JSON (owned items, notes, custom entries, learned barcodes) and OAuth authorization | [Google Privacy Policy](https://policies.google.com/privacy) |
| **Google Play Services / ML Kit Barcode Scanning** | On-device barcode decoding and OAuth sign-in helper | Barcode image frames processed on-device; Google account sign-in handled by Play Services for optional Drive sync | [Google Privacy Policy](https://policies.google.com/privacy) |
| **Fandom / Wikia CDN** (`static.wikia.nocookie.net`, `vignette.wikia.nocookie.net`, `worldofcarsdrivein.fandom.com`, `images.wikia.nocookie.net`) | Loading public die-cast reference thumbnail images | Standard HTTPS request metadata (IP address, user-agent, requested image URL) | [Fandom Privacy Policy](https://www.fandom.com/privacy-policy) |

The developer does **not** sell, rent, or broker personal data to any third party.

---

## 10. International Data Transfers

The developer does not transfer or host your data on developer-owned servers. However, if you opt into **Google Gemini API**, **Google Drive API**, or fetch **Fandom/Wikia** thumbnails, your device connects directly to servers operated by Google LLC or Fandom, Inc., which may be located outside your country (including in the United States). Such transfers are governed by those providers' respective data protection frameworks (such as Standard Contractual Clauses or adequacy decisions) and occur only under your direct configuration and consent.

---

## 11. Security Measures

We apply defense-in-depth protections to local and in-transit data:
- Hardware-backed **Android Keystore AES-256-GCM** encryption for your Gemini API key (`SecureKeyStore.kt`, fail-closed).
- Global HTTPS-only transport (`cleartextTrafficPermitted="false"`, `usesCleartextTraffic="false"`), OkHttp `ConnectionSpec.MODERN_TLS`, no blind redirects.
- Android cloud backup & device transfer exclusions (`allowBackup="false"`, `backup_rules.xml`, `data_extraction_rules.xml`).
- Drive ID injection validation, 5 MB Drive download cap, 20 MB shared-image read cap, CDN host allowlisting, and API error token redaction.
- For full technical details and vulnerability reporting, see [`SECURITY.md`](SECURITY.md).

---

## 12. Children's Privacy

Diecast Vault for Cars & Planes is a general-audience collector utility intended for hobbyists and collectors (including parents cataloging family collections). It does not knowingly collect personal information from children under 13 (or under the applicable age of digital consent under GDPR/LGPD). Because the app has no accounts, no tracking, and no developer servers, no children's personal data is collected by the developer. Parents or guardians who enable optional third-party Google APIs (Gemini or Google Drive) are responsible for ensuring compliance with Google's age requirements and account supervision policies.

---

## 13. Changes to This Privacy Policy & Contact

If future versions introduce new data flows, permissions, or third-party integrations, we will update this document, revise the "Last Updated" date, and request renewed in-app consent where required.

For privacy inquiries, DPO matters, or compliance questions:
- **Developer / Controller:** Brenno Murdocco (Australia)
- **Privacy / DPO Email:** murdstudios+carsapp@gmail.com
