# Terms of Use — Diecast Vault for Cars & Planes

**Application:** Diecast Vault for Cars & Planes (`com.murdstudios.diecastvault`)
**Public URL:** https://bmg3590.github.io/diecast-vault-legal/TERMS_OF_USE
**Version:** `1.0.0`
**Provider / Developer:** Brenno Murdocco (Australia)
**Contact Email:** murdstudios+carsapp@gmail.com
**Effective Date:** December 26, 2026
**Last Updated:** December 26, 2026

---

## 1. Acceptance of Terms

By installing, opening, or using **Diecast Vault for Cars & Planes** (the "App"), you agree to these Terms of Use and our [Privacy Policy](PRIVACY_POLICY.md). If you do not agree, do not use the App and uninstall it from your device.

---

## 2. Unofficial Fan-App Notice & Non-Affiliation

Diecast Vault for Cars & Planes is an **unofficial, independent fan-made cataloging tool**. It is **not** affiliated with, endorsed by, sponsored by, or officially connected to **The Walt Disney Company**, **Pixar Animation Studios**, **Mattel, Inc.**, or **Fandom, Inc.** All product names, character names, logos, and trademarks remain the property of their respective owners. See [`LICENSES_AND_ATTRIBUTIONS.md`](LICENSES_AND_ATTRIBUTIONS.md) for full trademark and attribution notices.

---

## 3. Free App & No Commercial Charges

Diecast Vault for Cars & Planes is provided **free of charge** for personal, non-commercial collecting use:
- **No app price / no subscription:** There are no paid tiers, recurring subscriptions, or hidden fees charged by the developer.
- **No in-app purchases or billing:** The App contains no payment processing, checkout flows, or paid upgrades.
- **No refunds applicable:** Because the developer does not sell products, subscriptions, or digital goods, no billing or refund transactions occur through the App.
- **No advertisements:** The App displays no ads, pop-ups, or sponsored placements.
- **No testimonials or paid endorsements:** The App does not publish or solicit sponsored reviews or fabricated testimonials.

---

## 4. Bring-Your-Own-Key (BYOK) Gemini API Pricing & Quota Transparency

Optional loose-vehicle visual matching uses the **Google Gemini Vision API** (`https://generativelanguage.googleapis.com/v1/interactions`) through a **Bring-Your-Own-Key (BYOK)** model:

- You supply your own API key from [Google AI Studio](https://aistudio.google.com/).
- **Developer markup:** Zero. Requests go directly from your device to Google under your own Google Cloud / AI Studio account.
- **Quotas & potential charges:** Free-tier limits, rate limits, model availability (`gemini-4-hydrogen`, fallbacks `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite`), and any paid-tier usage fees are **set solely by Google** under your Google account billing configuration. You are responsible for reviewing [Google Gemini API Pricing](https://ai.google.dev/gemini-api/docs/pricing) and monitoring your own API quotas/spend limits.
- **Key security:** Never share a debug APK compiled with your own `local.properties` key. Keep API keys restricted and rotate them promptly in Google AI Studio if exposed.
- **Optional feature:** You can use the offline catalog, manual search, barcode scanning, local backups, and Google Drive sync without supplying a Gemini API key.

---

## 5. Optional Google Drive Backup

- Connecting Google Drive is entirely optional and uses the least-privilege `drive.file` scope to manage only `Diecast Vault/collection.json` (or existing legacy `Pixar Diecast Vault/collection.json`) in your own Google Drive.
- Storage quotas, availability, and account security for Google Drive are governed by your Google Account terms.
- Always retain periodic **Settings -> Export Collection JSON** backups for irreplaceable collection records.

---

## 6. AI Visual Matching Accuracy & Collector Verification Disclaimer

Visual die-cast identification powered by AI (and community-sourced catalog data) is **assistive only and may be inaccurate**:

- Many Disney·Pixar Cars and Planes releases share identical molds with subtle differences in **decals, facial expressions, metallic/matte finishes, wheel rims, packaging series, or chase variants**.
- **AI Transparency:** Match candidates returned by Gemini Vision are probabilistic suggestions — **not** guarantees of exact edition, authenticity, rarity, or market value.
- **Verify Before Buying or Cataloging:** You are solely responsible for visually inspecting and verifying the actual vehicle (using the side-by-side comparison view, catalog details, packaging, or baseplate codes) before purchasing, selling, trading, or recording an item as owned.
- The developer is **not** responsible for duplicate purchases, missed purchases, misidentified variants, or financial/trading decisions made in reliance on AI results, barcode lookups, or catalog entries.

---

## 7. Acceptable Use

You agree not to:
1. Use the App for any unlawful, fraudulent, or infringing purpose.
2. Upload illegal, harmful, or infringing images through the App's Share-to-Check or Gemini Vision workflows, or violate Google's [Generative AI Prohibited Use Policy](https://policies.google.com/terms/generative-ai/use-policy) or [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms).
3. Distribute modified APKs that impersonate the App, strip required attributions, or embed unauthorized API keys, tracking SDKs, or malware.
4. Abuse or scrape third-party services (including Fandom/Wikia CDNs or Google APIs) through automated misuse of the App.

---

## 8. Intellectual Property & Catalog Data

- **App Code:** Subject to the repository's licensing terms (all rights reserved unless otherwise specified by a `LICENSE` file).
- **Third-Party Libraries:** Governed by their respective open-source or Google SDK licenses listed in [`LICENSES_AND_ATTRIBUTIONS.md`](LICENSES_AND_ATTRIBUTIONS.md).
- **Catalog Data & Thumbnails:** Derived from `worldofcarsdrivein.fandom.com` under **Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0)** where applicable.
- **Your Collection Data:** You retain full ownership of your personal notes, custom entries, owned photos, and exported `collection.json` backups.

---

## 9. "AS-IS" Warranty Disclaimer

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW (INCLUDING AUSTRALIAN CONSUMER LAW, BRAZILIAN CDC, AND EU/EEA CONSUMER LAW WHERE NON-WAIVABLE RIGHTS APPLY), DIECAST VAULT FOR CARS & PLANES AND ITS BUNDLED CATALOG ARE PROVIDED **"AS IS" AND "AS AVAILABLE"**, WITHOUT WARRANTIES OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY, COMPLETENESS, CONTINUOUS AVAILABILITY, OR NON-INFRINGEMENT.

The developer does not warrant that:
- Every released Cars (1:55) or Planes die-cast variant is included in the offline catalog.
- Thumbnail URLs hosted by third-party CDNs will remain permanently reachable.
- Barcode lookups or AI visual matches will be error-free or uninterrupted.
- Third-party APIs (Google Gemini, Google Drive) will remain unchanged, free, or continuously available.

---

## 10. Limitation of Liability

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, Brenno Murdocco SHALL NOT BE LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, OR PUNITIVE DAMAGES, OR ANY LOSS OF DATA, COLLECTION RECORDS, API CREDITS, PROFITS, OR PURCHASING LOSSES ARISING OUT OF OR RELATED TO YOUR USE OF (OR INABILITY TO USE) THE APP, THIRD-PARTY APIS, OR AI MATCHING OUTPUTS, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

Nothing in these Terms excludes or limits any liability that cannot legally be excluded or limited under applicable mandatory consumer protection laws.

---

## 11. Suspension, Discontinuation & Updates

Because the App is free and serverless, the developer may update, modify, or discontinue maintenance of the App or its integration with external APIs at any time without prior notice. If an external provider (such as Google or Fandom) changes its API, pricing, or terms, affected optional features may stop functioning until updated.

---

## 12. Changes to These Terms

We may revise these Terms from time to time. Updated versions will be posted in the repository with a revised "Last Updated" date. Continued use of the App after an update constitutes acceptance of the revised Terms.

---

## 13. Provider Identification & Contact

- **Provider / Developer:** Brenno Murdocco
- **Contact Email:** murdstudios+carsapp@gmail.com
- **Privacy / DPO Contact:** murdstudios+carsapp@gmail.com
- **Security Reports:** murdstudios+carsapp@gmail.com (see [`SECURITY.md`](SECURITY.md))
- **Governing Law:** Australia (without prejudice to mandatory consumer protection rules in your country of residence).
