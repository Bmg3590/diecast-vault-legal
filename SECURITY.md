# Security Policy & Vulnerability Management

**Project:** Diecast Vault for Cars & Planes (`com.murdstudios.diecastvault`)
**Version Covered:** `1.0.0` (Android, `minSdk = 26`, `targetSdk = 35`)
**Architecture:** Local-first, serverless native Android application (no developer-operated backend or centralized user database)
**Last Updated:** December 26, 2026

---

## 1. Reporting a Vulnerability (Responsible Disclosure)

If you discover a security vulnerability, privacy flaw, or secret exposure in Diecast Vault for Cars & Planes, please report it privately rather than opening a public GitHub issue or posting exploit details publicly.

- **Security Contact:** murdstudios+carsapp@gmail.com
- **Alternative Channel:** GitHub Private Vulnerability Reporting (Security tab -> *Report a vulnerability*, when enabled on the repository)

Please include:
1. Affected version/commit SHA and build type (`debug` vs. `release`).
2. Android version and device model (if runtime-specific).
3. Minimal reproduction steps, proof of concept, or affected file/class path.
4. Potential impact (e.g., API key exposure, OAuth scope escalation, intent handling bypass, backup injection).

### Disclosure Expectations
- **Acknowledgement:** Within 48 hours of receipt (within 24 hours for Critical reports).
- **Status Updates:** At least weekly until resolved, or at each SLA milestone.
- **Coordinated Disclosure:** Please allow up to 90 days (or completion of the applicable SLA below) for remediation before public disclosure. We do not operate a paid bug bounty program at this time.

---

## 2. Supported Versions

| Version | Supported | Notes |
| --- | --- | --- |
| `1.0.x` | Yes | Current release; receives security fixes |
| `< 1.0.0` | No | Pre-release / unsupported |

---

## 3. CVE & Vulnerability Management SLA

All reported defects and dependency advisories (from GitHub Dependabot, OSV/NVD, Android Lint, or manual audits) are inventoried, triaged by CVSS severity and real-world reachability in our serverless Android threat model, prioritized, and remediated according to the following SLAs:

| Severity | CVSS v3.1 / Risk Criteria | Triage & Inventory | Target Remediation SLA | Action Required |
| --- | --- | --- | --- | --- |
| **Critical** | 9.0–10.0 (or active exploit, leaked signing key/API key, RCE, arbitrary file read/write via intents) | Immediate (<= 4 hours) | **24 hours** | Emergency patch release, revoke/rotate affected credentials immediately, notify affected users if applicable |
| **High** | 7.0–8.9 (privilege/OAuth scope abuse, TLS bypass, local keystore downgrade, severe dependency CVE reachable in app) | Within 24 hours | **7 days** | Patch release and regression unit test in `SecurityHardeningTest.kt` or equivalent |
| **Medium** | 4.0–6.9 (defense-in-depth gaps, non-trivial DoS on bounded reads, reachable moderate CVEs) | Within 5 business days | **30 days** | Include in next scheduled release or hotfix PR |
| **Low** | 0.1–3.9 (hardening enhancements, low-impact Lint warnings, unreachable transitive CVEs) | Within 14 business days | **90 days** | Track in backlog, resolve during routine dependency/maintenance updates |

### Inventory & Prioritization Process
1. **Inventory:** Track affected Gradle artifact coordinate, current version, fixed version, advisory ID (CVE/GHSA), and whether the vulnerable code path is reachable inside `com.murdstudios.diecastvault`.
2. **Prioritization:** Adjust priority upward for issues touching `SecureKeyStore.kt`, `InputSanitizer`, `ACTION_SEND` intent handling, OkHttp TLS configuration, Gemini API calls, or Google Drive OAuth sync.
3. **Remediation & Verification:** Update the dependency or code, add a targeted unit test, verify `./gradlew testDebugUnitTest lintDebug` passes, and document the fix in release notes.

---

## 4. Dependency Auditing & Build Hygiene

Security checks run continuously across local development, pull requests, and automated updates:

- **Automated Dependency Updates:** `.github/dependabot.yml` opens weekly pull requests for `gradle` (`/`) and `github-actions` (`/`).
- **CI Verification & Secret Scanning:** `.github/workflows/ci-security.yml` runs on every push and pull request targeting `main` or `master` with least-privilege `permissions: contents: read`. It executes:
  - `./gradlew testDebugUnitTest lintDebug` (including unit tests in `SecurityHardeningTest.kt` and Android Lint security checks).
  - Secret-leak checks confirming `local.properties` is never tracked and scanning tracked files for leaked Google API keys (`AIza*`), Gemini keys (`AQ.*`), OAuth tokens (`ya29.*`), and private key headers.
- **Release Build Hardening (`app/build.gradle.kts`):**
  - `DEFAULT_GEMINI_API_KEY` is hard-coded to `""` in `release` builds so developer keys are never baked into distributable APKs.
  - R8 minification and resource shrinking are enabled (`isMinifyEnabled = true`, `isShrinkResources = true`).
  - Debug builds may read `GEMINI_API_KEY` from gitignored `local.properties` strictly for personal local testing.
- **Periodic Manual Review:** Before cutting a release, verify `app/build.gradle.kts` dependencies against NVD/GHSA advisories, review `AndroidManifest.xml` exported components/permissions, and confirm `network_security_config.xml`, `backup_rules.xml`, and `data_extraction_rules.xml` remain strict.

---

## 5. Incident Response Runbook

Because Diecast Vault for Cars & Planes has no backend server and does not store user data centrally, incidents generally fall into four categories:

### 5.1 Leaked Gemini API Key or Pre-Filled APK
1. **Contain:** Immediately revoke or delete the exposed key in [Google AI Studio](https://aistudio.google.com/apikey).
2. **Assess:** Inspect API usage quotas/billing logs in Google Cloud / AI Studio for unauthorized calls.
3. **Remediate:**
   - Rotate to a new key (never commit it; keep `local.properties` gitignored).
   - If the key was committed to Git, purge it from history (e.g., `git filter-repo`) and verify `.github/workflows/ci-security.yml` blocks recurrence.
   - If a debug APK built with `GEMINI_API_KEY` was shared, treat that key as permanently compromised and instruct recipients to delete the APK and install a `release` build (`DEFAULT_GEMINI_API_KEY = ""`).
4. **Verify:** Run a clean build and secret scan.

### 5.2 Compromised or Over-Scoped OAuth / Google Drive Access
1. **Contain:** Instruct affected users (or the developer, for test accounts) to revoke app access at [Google Account Permissions](https://myaccount.google.com/permissions) and use **Settings -> Disconnect Google Drive** inside the app.
2. **Assess:** Verify the OAuth client configuration in Google Cloud Console requests only `https://www.googleapis.com/auth/drive.file`. Check whether any Drive IDs, backup payloads, or signing certificate SHA-1 fingerprints were misused.
3. **Remediate:** Rotate/delete compromised OAuth client IDs in Google Cloud Console if the signing keystore was exposed, tighten validation in app code, and ship a patched release.

### 5.3 Critical or High Vulnerable Dependency (CVE)
1. **Identify:** Confirm affected version and whether the vulnerable API is reachable on Android (`minSdk = 26`).
2. **Mitigate:** Upgrade to the patched artifact version (or disable/guard the affected feature path if no upstream fix exists yet).
3. **Test:** Run `./gradlew testDebugUnitTest lintDebug` and smoke-test affected flows (CameraX, Gemini Vision, Drive sync, Coil image loading).
4. **Release:** Publish a patched APK within the SLA table above and note the CVE ID in release notes.

### 5.4 Compromised or Malicious Backup File (`collection.json`)
1. **Contain:** Disconnect Drive sync and halt automatic restores from the affected file.
2. **Assess:** Inspect the JSON payload size (enforced 5 MB download cap) and sanitized fields (`InputSanitizer`, schema deserialization constraints) for malformed IDs, oversized strings, or unexpected thumbnail URLs outside the allowlist.
3. **Remediate:** Restore from a trusted local JSON export or clean Drive backup, harden payload validation/sanitization rules, add regression tests, and release an update.

---

## 6. Incident Notification Policy (LGPD Art. 48 / GDPR Art. 33–34)

Diecast Vault for Cars & Planes operates as a **local-first, serverless application**. The developer does **not** run servers, does **not** collect telemetry, and does **not** maintain a centralized database of user collections, photos, email addresses, or API keys.

Consequently:
- **Local device loss/compromise:** Data residing exclusively on a user's phone (encrypted API key in Android Keystore, Room database, saved photos) is under the user's physical/OS control. The developer has no visibility into or custody over that event.
- **Developer-side or app-code security incident** (e.g., a severe vulnerability in distributed APK code, a compromised repository/signing key, or a flaw that exposes user data to unauthorized parties):
  1. **Assessment:** Determine promptly whether the incident creates a risk or relevant damage to users' rights and freedoms.
  2. **LGPD Art. 48 (Brazil — ANPD & Data Subjects):** If an incident may entail risk or relevant damage to personal data processed under developer control, notify the ANPD and affected data subjects within a reasonable timeframe (aligning operationally with ANPD guidance of 3 business days where applicable), detailing the nature of affected data, technical/security measures adopted, risks, and mitigation steps.
  3. **GDPR Art. 33–34 (EU/EEA — Supervisory Authority & Data Subjects):** Where a personal data breach under developer control is likely to result in a risk to rights and freedoms, notify the relevant supervisory authority without undue delay and, where feasible, within **72 hours** of becoming aware. If high risk exists, communicate directly to affected individuals via public security advisories, repository notices, and release notes (since the developer holds no user contact directory).
  4. **Third-Party Processor Incidents (Google / Fandom):** Incidents originating inside Google Gemini API, Google Drive API, or Fandom/Wikia CDNs are subject to those providers' own breach notification obligations under their respective terms. The developer will promptly publish guidance if a third-party incident directly impacts app integration.

---

## 7. Threat Model & Least-Privilege Matrix

### 7.1 High-Level Security Controls
| Control Area | Implementation |
| --- | --- |
| **API Key Storage** | Encrypted at rest via hardware-backed Android Keystore **AES-256-GCM** (`SecureKeyStore.kt`, fail-closed — refuses plaintext fallback on failure). |
| **Local Data Storage** | Room SQLite (`pixar_diecast_vault.db`) and DataStore (`vault_prefs`) inside Android app-private sandbox. |
| **Backup Exclusion** | `android:allowBackup="false"`, plus explicit exclusions for `database`, `file/scans`, `file/datastore`, and `sharedpref` in `backup_rules.xml` and `data_extraction_rules.xml`. |
| **Transport Security** | `cleartextTrafficPermitted="false"` (`network_security_config.xml`), `usesCleartextTraffic="false"`, OkHttp `ConnectionSpec.MODERN_TLS`, no blind redirects. |
| **Image & AI Privacy** | EXIF metadata stripped via resize/re-encode to JPEG (max 1024px) before Gemini API upload; `store=false` requested; raw CameraX captures deleted after processing; explicit consent dialog required before any photo leaves device. |
| **Share-to-Check Input** | Accepts `content://` URIs only (rejects `file://`, `http://`, `https://`), enforces 20 MB bounded read, prunes temporary scan cache after 1 hour TTL. |
| **Network Allowlist** | Catalog thumbnails restricted strictly to HTTPS URLs on `static.wikia.nocookie.net`, `vignette.wikia.nocookie.net`, `worldofcarsdrivein.fandom.com`, and `images.wikia.nocookie.net`. |
| **Drive Sync Hardening** | Drive file/folder ID validation blocks path/query injection; 5 MB download cap; JSON payload sanitization before import. |
| **Error Redaction** | API error strings redact `AQ.*`, `AIza*`, and `Bearer *` tokens and truncate length before UI display. |
| **Release Binary Hardening** | `DEFAULT_GEMINI_API_KEY = ""`, R8 code shrinking (`isMinifyEnabled = true`), resource shrinking (`isShrinkResources = true`). |

### 7.2 Primary Threats Considered
- **Extracted APK Secrets:** Mitigated by keeping `release` `DEFAULT_GEMINI_API_KEY = ""`, keeping `local.properties` gitignored, and running CI secret scans.
- **Unencrypted API Key Theft:** Mitigated by Android Keystore AES-256-GCM encryption (fail-closed) and cloud/device backup exclusions.
- **Malicious Shared Intents (`ACTION_SEND`):** Mitigated by allowing only `content://` schemes and capping stream reads at 20 MB.
- **SSRF / Untrusted Image Redirects / Cleartext MitM:** Mitigated by global HTTPS-only config, `MODERN_TLS`, disabled blind redirects, and explicit CDN hostname allowlisting.
- **Over-broad Cloud Access / Malicious Backup Injection:** Mitigated by `drive.file` scope, Drive ID regex validation, 5 MB cap, and payload sanitization.
- **Accidental Metadata Leakage to AI Provider:** Mitigated by EXIF stripping (resize/re-encode <= 1024px JPEG), `store=false`, and explicit opt-in consent.
- **Out-of-Scope Threats:** Physically rooted devices with compromised OS/Keystore, malware holding Accessibility/root privileges on the user's device, or user-side compromise of their own Google Account / AI Studio key.

### 7.3 Permissions & OAuth Scope Matrix
| Permission / Scope | Type | Justification (Least Privilege) | Optional / Revocable |
| --- | --- | --- | --- |
| `android.permission.INTERNET` | Normal permission | Required for optional thumbnail fetching from allowlisted wiki CDNs, BYOK Gemini Vision API calls, and optional Google Drive sync. | Core networking; AI & Drive calls require user action/consent |
| `android.permission.ACCESS_NETWORK_STATE` | Normal permission | Allows checking connectivity before attempting thumbnail fetches, AI scans, or scheduled Drive syncs. | Read-only state check |
| `android.permission.CAMERA` | Dangerous (runtime) permission | Used only when the user opens the CameraX loose-vehicle visual scanner or ML Kit barcode scanner. Hardware feature marked `android.hardware.camera` (`required="false"`). | Yes — revocable anytime in Android Settings; users can browse catalog, use gallery picker, or Share-to-Check without camera access |
| `https://www.googleapis.com/auth/drive.file` | Google OAuth 2.0 scope | Least-privilege Drive scope; grants access **only** to the `Diecast Vault/collection.json` (or legacy `Pixar Diecast Vault/collection.json`) file created by this app. Cannot read, modify, or delete any other file in the user's Google Drive. | Yes — optional feature; revocable anytime in Settings or Google Account Permissions |

No location, contacts, microphone, SMS, call log, background location, or broad storage (`MANAGE_EXTERNAL_STORAGE`) permissions are requested.
