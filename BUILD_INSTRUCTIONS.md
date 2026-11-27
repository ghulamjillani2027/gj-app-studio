# Build & Installation Instructions

## Prerequisites (Workstation / CI)
- JDK 11+ (or Android Studio Ladybug / Meerkat+)
- Android SDK 36 (`compileSdk = 36`, `minSdk = 24`, `targetSdk = 36`)
- Gradle CLI (`gradle`, not `./gradlew` in the AI Studio container)

## Commands for GJ App Studio
1. **Build Debug APK** (outputs `app/build/outputs/apk/debug/app-debug.apk`, verified **24,018,469 bytes**, SHA-256 `e7e07b61589aa8011183191c9bf67388ec28ef80c4985f5fdae04e784887d7df`):
   ```
   ./gradlew assembleDebug
   ```
   *(In the AI Studio container, use `gradle assembleDebug`.)*
2. **Build Signed Release APK** (requires your own upload keystore & passwords via `KEYSTORE_PATH`, `STORE_PASSWORD`, and `KEY_PASSWORD`, alias `upload`):
   ```
   KEYSTORE_PATH=/path/to/my-upload-key.jks STORE_PASSWORD=... KEY_PASSWORD=... ./gradlew assembleRelease
   ```
3. **Run All Unit, Robolectric & Compose UI Tests** (verified **24/24 passing**):
   ```
   ./gradlew :app:testDebugUnitTest
   ```
4. **Run Android Lint** (verified **0 errors**, 66 non-fatal warnings):
   ```
   ./gradlew lintDebug
   ```

## First Launch & Daily Usage on Android
1. Install `GJAppStudio-v1.0-debug.apk` (`app/build/outputs/apk/debug/app-debug.apk`) on your Android device (enable **Install unknown apps** if prompted).
2. On first launch, create your personal **PIN or Password** and **Recovery Question/Answer**, and record the **16-character one-time Recovery Code**.
3. From the Botanical-Tech Light **Dashboard**, tap **New Project**, open **Health & Diagnostics**, or open the top-left **Side Menu** for all **15 sections**: *Dashboard, New Project, My Applications, Pending Work, Completed Work, Clients, Project Cost & Time Estimator, Project History, Finance and Payments, Backup and Recovery, Build and Export, Testing and Security, Health and Diagnostics, Settings, Help and About*.
4. Use the **Top-Right Three-Dot Menu** (`MoreVert`) for quick access to Settings, Health & Diagnostics, Project Cost & Time Estimator, Help & About, or non-destructive **Lock / Logout** (`logoutSession()`), and use the TopAppBar back arrow or hardware Back gesture to return through `navBackStack`.
5. To verify Studio integrity anytime, open **Health and Diagnostics** (`Scan Now`), review crash recovery alerts if any, inspect SQLite/backup/AI health checks, and export a secret-redacted `.md` diagnostic report via SAF.
6. To estimate client project costs, open **Project Cost & Time Estimator** from the Side Menu or **Settings**, customize your studio rates, analyze English/Urdu requirements, optionally check official URLs & USD/PKR FX rates when online, save versions, or export a `.md` proposal via SAF.
7. To modify a specific app, open **My Applications -> Edit Application** — all changes, AI previews, code edits, and SQLite tables apply strictly to that single project.

## Exporting & Building Independent Client Apps (Workstation OR Zero-PC Mobile)
1. Open **Build and Export** from the Side Menu (or **QA & Export** inside a specific app's **Edit Application** workspace).
2. Confirm all Gradle/Manifest/Wrapper/ProGuard/Workflow files show `Present` and tap **Export ZIP** via Android's file picker.
3. **Zero-PC Mobile Method (No Laptop Needed)**: Unzip or upload the exported files into a private GitHub repository from your mobile browser — `.github/workflows/build-client-apk.yml` automatically builds `client-app-debug.apk` for free under the **Actions** tab (full EN/UR steps are inside `NO_PC_MOBILE_GUIDE.md` in the ZIP).
4. **Workstation Method**: Unzip on a PC/Mac and run `gradle assembleDebug` (or open in Android Studio).
