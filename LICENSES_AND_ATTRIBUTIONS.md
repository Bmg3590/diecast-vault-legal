# Licenses, Trademarks & Third-Party Attributions

**Application:** Diecast Vault for Cars & Planes (`com.murdstudios.diecastvault`)
**Version:** `1.0.0`
**Last Updated:** December 26, 2026

---

## 1. Unofficial Fan-App & Trademark Disclaimer

**Diecast Vault for Cars & Planes** is an unofficial, independent fan-made collecting and inventory utility. It is **not** produced, affiliated with, endorsed, sponsored, or approved by:

- **The Walt Disney Company**
- **Pixar Animation Studios**
- **Mattel, Inc.**
- **Fandom, Inc.**

*Disney*, *Pixar*, *Cars*, *Planes*, *Lightning McQueen*, *Mater*, *Dusty Crophopper*, and all related character names, vehicle names, logos, series names, and imagery are trademarks and/or copyrights of their respective owners. All references to these trademarks in the catalog and user interface are strictly nominative and descriptive, solely to help collectors identify die-cast releases they own or seek.

---

## 2. Bundled Offline Catalog Data & Thumbnails

The bundled offline catalog (`app/src/main/assets/catalog.json` — **1,436** Cars 1:55 scale releases with 1,399 thumbnail links, and **119** Planes releases with 117 thumbnail links) and thumbnail image references were compiled from community-maintained wiki documentation at:

- **Source:** [World of Cars Drive-In Wiki (Fandom)](https://worldofcarsdrivein.fandom.com/)
- **License (Wiki Text & Data):** [Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0)](https://creativecommons.org/licenses/by-sa/3.0/)
- **Image Hosting CDNs (allowlisted HTTPS-only):**
  - `https://static.wikia.nocookie.net`
  - `https://vignette.wikia.nocookie.net`
  - `https://worldofcarsdrivein.fandom.com`
  - `https://images.wikia.nocookie.net`

Thumbnail image files are **not** bundled directly inside the APK; they are **OFF by default** and are only loaded on demand over HTTPS from the allowlisted wiki CDNs above when a user explicitly enables **Community Wiki Reference Photos** in Settings. Copyright in underlying product photography, packaging art, and character designs remains with their respective rights holders (Disney/Pixar/Mattel and individual wiki contributors, as applicable).

If you are a rights holder or contributor and believe any catalog entry or reference link requires correction or removal, please contact murdstudios+carsapp@gmail.com.

---

## 3. Open-Source & Third-Party Android Libraries

Dependency versions below match `app/build.gradle.kts` (`versionName = "1.0.0"`).

### 3.1 Runtime Libraries

| Library / Artifact | Version | License / Terms | Source / Reference |
| --- | --- | --- | --- |
| `androidx.compose:compose-bom` (incl. `ui`, `ui-graphics`, `ui-tooling-preview`, `material3`, `material-icons-extended`) | `2024.12.01` | Apache License 2.0 | [Jetpack Compose](https://developer.android.com/compose) |
| `androidx.core:core-ktx` | `1.15.0` | Apache License 2.0 | [AndroidX Core](https://developer.android.com/jetpack/androidx/releases/core) |
| `androidx.lifecycle:lifecycle-runtime-ktx` | `2.8.7` | Apache License 2.0 | [AndroidX Lifecycle](https://developer.android.com/jetpack/androidx/releases/lifecycle) |
| `androidx.lifecycle:lifecycle-runtime-compose` | `2.8.7` | Apache License 2.0 | [AndroidX Lifecycle](https://developer.android.com/jetpack/androidx/releases/lifecycle) |
| `androidx.lifecycle:lifecycle-viewmodel-compose` | `2.8.7` | Apache License 2.0 | [AndroidX Lifecycle](https://developer.android.com/jetpack/androidx/releases/lifecycle) |
| `androidx.activity:activity-compose` | `1.9.3` | Apache License 2.0 | [AndroidX Activity](https://developer.android.com/jetpack/androidx/releases/activity) |
| `androidx.navigation:navigation-compose` | `2.8.5` | Apache License 2.0 | [AndroidX Navigation](https://developer.android.com/jetpack/androidx/releases/navigation) |
| `androidx.room:room-runtime`, `room-ktx`, `room-compiler` (KSP) | `2.6.1` | Apache License 2.0 | [AndroidX Room](https://developer.android.com/jetpack/androidx/releases/room) |
| `androidx.camera:camera-core`, `camera-camera2`, `camera-lifecycle`, `camera-view` | `1.4.1` | Apache License 2.0 | [AndroidX CameraX](https://developer.android.com/jetpack/androidx/releases/camera) |
| `io.coil-kt:coil-compose` | `2.7.0` | Apache License 2.0 | [Coil](https://github.com/coil-kt/coil) |
| `androidx.exifinterface:exifinterface` | `1.3.7` | Apache License 2.0 | [AndroidX ExifInterface](https://developer.android.com/jetpack/androidx/releases/exifinterface) |
| `com.squareup.okhttp3:okhttp` | `4.12.0` | Apache License 2.0 | [OkHttp](https://github.com/square/okhttp) |
| `org.jetbrains.kotlinx:kotlinx-serialization-json` | `1.7.3` | Apache License 2.0 | [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization) |
| `org.jetbrains.kotlinx:kotlinx-coroutines-android` | `1.9.0` | Apache License 2.0 | [kotlinx.coroutines](https://github.com/Kotlin/kotlinx.coroutines) |
| `org.jetbrains.kotlinx:kotlinx-coroutines-play-services` | `1.9.0` | Apache License 2.0 | [kotlinx.coroutines](https://github.com/Kotlin/kotlinx.coroutines) |
| `androidx.datastore:datastore-preferences` | `1.1.1` | Apache License 2.0 | [AndroidX DataStore](https://developer.android.com/jetpack/androidx/releases/datastore) |
| `androidx.work:work-runtime-ktx` | `2.10.0` | Apache License 2.0 | [AndroidX WorkManager](https://developer.android.com/jetpack/androidx/releases/work) |
| `com.google.mlkit:barcode-scanning` | `17.3.0` | **Proprietary** — Google ML Kit Terms of Service / Android SDK Terms | [ML Kit Terms](https://developers.google.com/ml-kit/terms) |
| `com.google.android.gms:play-services-auth` | `21.3.0` | **Proprietary** — Google Play Services / Android Software Development Kit License Agreement | [Android SDK Terms](https://developer.android.com/studio/terms) |

> **Note on Proprietary Google SDKs:** `com.google.mlkit:barcode-scanning` and `com.google.android.gms:play-services-auth` are distributed under Google's proprietary SDK license terms, not open-source licenses. Barcode scanning executes on-device; OAuth sign-in supports optional Google Drive sync using the least-privilege `drive.file` scope.

### 3.2 Test & Build Tooling

| Library / Plugin | Version | License |
| --- | --- | --- |
| `junit:junit` | `4.13.2` | Eclipse Public License 1.0 (`EPL-1.0`) |
| `org.jetbrains.kotlinx:kotlinx-coroutines-test` | `1.9.0` | Apache License 2.0 |
| Android Gradle Plugin (`com.android.application`) | Build script version | Apache License 2.0 |
| Kotlin & Compose / Serialization Gradle Plugins (`org.jetbrains.kotlin.*`) | Build script version | Apache License 2.0 |
| Kotlin Symbol Processing (`com.google.devtools.ksp`) | Build script version | Apache License 2.0 |

### 3.3 External Services (Accessed Directly by User Device)

| Service | Usage | Terms Reference |
| --- | --- | --- |
| **Google Gemini API** (BYOK) | Optional loose-vehicle visual matching (`store=false`) | [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms) |
| **Google Drive API** (`drive.file` scope) | Optional cloud backup (`Diecast Vault/collection.json`) | [Google APIs Terms of Service](https://developers.google.com/terms) |

---

## 4. License Texts

- **Apache License 2.0:** <https://www.apache.org/licenses/LICENSE-2.0>
- **Eclipse Public License 1.0 (EPL-1.0):** <https://www.eclipse.org/legal/epl-v10.html>
- **Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0):** <https://creativecommons.org/licenses/by-sa/3.0/>
- **Google Android SDK License Agreement:** <https://developer.android.com/studio/terms>
- **Google ML Kit Terms of Service:** <https://developers.google.com/ml-kit/terms>
