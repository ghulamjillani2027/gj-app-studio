# Known Issues & Environment Limitations

1. **On-Device APK Compilation Inside Handset App (`NOT_SUPPORTED`)**
   - Android phones running GJ App Studio do not bundle a full JDK, Gradle build daemon, or Android SDK `aapt2`/`d8` toolchain to compile a *client* app offline inside the mobile app itself.
   - **Note on GJ App Studio APK**: Compiling GJ App Studio's own APK in this build environment or workstation **IS supported** (`compile_applet` / `gradle assembleDebug` produces `app/build/outputs/apk/debug/app-debug.apk`).
   - **Zero-PC Mobile Mitigation for Client Apps**: Every exported Android client `.zip` now includes a ready-to-run `.github/workflows/build-client-apk.yml` and bilingual `NO_PC_MOBILE_GUIDE.md` alongside `AppDatabaseHelper.kt`, `proguard-rules.pro`, `BUILD_GUIDE.md`, and `SIGNING_CHECKLIST.md`, so you can upload/commit the ZIP to a free GitHub repository from your phone browser and download the compiled `client-app-debug.apk` directly onto your Android phone with zero PC/laptop needed.
2. **Instrumented Emulator UI Tests (`NOT_SUPPORTED` in cloud container)**
   - Neither ADB nor an Android Emulator is accessible to the agent execution container, so `androidTest` Espresso runs and live physical-phone testing cannot run automatically here.
   - **Mitigation**: Automated verification uses fast JVM unit tests, Robolectric database/migration/diagnostics/crash-recovery/ZIP/SQLite/security tests, and Robolectric Compose UI navigation tests (`gradle :app:testDebugUnitTest` — **24/24 passing**).
3. **Persistent Release APK Signing Keystore (`KEYSTORE_PATH` / `STORE_PASSWORD` / `KEY_PASSWORD`)**
   - `signingConfigs.release` requires a persistent owner upload keystore (`my-upload-key.jks`, alias `upload`) and passwords supplied via environment variables / AI Studio Secrets.
   - For immediate personal Android testing, the deterministically signed Debug APK (`app-debug.apk`, `24,018,469` bytes) is built and verified.
4. **Continuous 24/7 Server Monitoring vs Periodic Phone Diagnostics**
   - Android Doze and background execution limits prevent guaranteed 24/7 high-frequency HTTP polling from a handset.
   - **Mitigation**: GJ App Studio schedules a 12-hour WorkManager `StudioHealthWorker` for lightweight local Studio self-diagnostics, provides live single/batch on-demand HTTP health checks (`Ping Now` / `Ping All`), and generates/saves a free self-hosted Bash cron script (`ops/monitor_health.sh`) for continuous server-side monitoring.
5. **Cloud AI Live Verification**
   - Firebase AI Logic (`gemini-3.8-flash`) and App Check are configured and compiled, and Custom Ollama/BYOK endpoints use live OkHttp requests, while live remote LLM inference depends on runtime device connectivity and App Check attestation on a real Android device.
6. **Live Official Pricing & FX Lookup Availability**
   - Read-only HTTP checks against official provider URLs and `open.er-api.com` require active internet on a real device, and provider HTML pages may use dynamic rendering or region-specific taxes. Therefore, items whose exact current tier cannot be reliably confirmed stay labeled `Unknown — Verify Current Rate` or `Approximate Estimate` until the owner confirms or edits them manually.
7. **Non-Fatal Android Lint Warnings**
   - `gradle lintDebug` completes with **0 errors** and **66 non-fatal warnings** (older dependency version suggestions in `libs.versions.toml`, unused palette color resources, `ApplySharedPref`/`UseKtx` style hints in `SecretVaultStore`/`AppCheckInitializer`, `DiscouragedApi` resource lookup fallback in `AppCheckInitializer`, and `IconLauncherShape` raster mipmap lint note).
