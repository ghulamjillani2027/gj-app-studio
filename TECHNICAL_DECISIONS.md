# Technical Decisions

1. **Zero-Cost, Offline-First Local Storage (Room v3 + DataStore + SAF)**
   - Upgraded Room SQLite (`studio_core_private.db`) cleanly to **version 3** via lossless `MIGRATION_1_2` (`project_estimates` table with `SET_NULL` client/project FKs) and lossless `MIGRATION_2_3` (`diagnostic_events` table plus 4 audit columns on `ai_commands`), preserving all owner client/project/finance/backup records without data loss.
   - Defaulted UI theme to **Botanical-Tech Light** (`ThemeMode.LIGHT`) with optional Dark & System modes in DataStore settings (`_settings` StateFlow kept synchronously updated on change).
   - Added `PricingProfileStore` (SharedPreferences JSON) to persist custom developer hourly/daily/fixed rates and third-party expense overrides locally.
2. **Requirement-Driven Client Isolation (Zero Prebuilt Template Dependence)**
   - Removed the prebuilt business template gallery from the main UI workflow in favor of `NewProjectScreen`, which derives screens, SQLite tables, and tasks directly from the owner's natural-language English/Urdu requirements.
   - `ApplicationDetailWorkspaceScreen` scopes every edit, AI change preview, UI change, file commit, DB table, and QA check strictly to the single `targetProjectId`.
3. **Word-Boundary AI Intent Routing & Validation-Gated Completion**
   - Switched offline/planner classification to explicit word-boundary regex matching so nouns like `"application"` never misfire as project creation instead of theme or UI edits.
   - Enforced `NEEDS_CLARIFICATION` for ambiguous prompts, `AWAITING_APPROVAL` for destructive schema/record modifications, `SUGGESTION_ONLY` for technical questions, and mandatory `CodeDiffAndSqlTester` Kotlin syntax + in-memory SQLite validation before allowing `CommandStatus.COMPLETED`.
4. **Hardened Personal Access Security & Non-Destructive Sessions**
   - Upgraded `KeystoreCryptoManager` to **PBKDF2WithHmacSHA256** (100,000 iterations, random 16-byte salt, constant-time byte comparison) while maintaining legacy verification fallback for older stored digests.
   - PIN hashes are sealed with Android Keystore AES-256-GCM when available (`SecretVaultStore`), paired with a 5-attempt / 30s lockout rate limiter, configurable inactivity auto-lock (`1/5/15/30` min), personal recovery question/answer, hashed one-time 16-char recovery code, and non-destructive `logoutSession()`.
5. **15-Section Side Navigation Drawer, Top-Right Overflow Menu & Back Stack**
   - Organized top-level navigation into a 15-destination `ModalNavigationDrawer` paired with a clean Top-Right Three-Dot Overflow Menu (`MoreVert`), stateful `navBackStack` with `top_back_btn` + Jetpack `BackHandler`, and a 5-section `StudioSettingsScreen`.
6. **Non-Destructive Self-Diagnostics, Crash Handler & WorkManager Health Scans**
   - Added `StudioCrashHandler` (`last_crash.json`), 12-hour `StudioHealthWorker` (`CoroutineWorker`), and `StudioDiagnosticsEngine` covering SQLite `PRAGMA integrity_check`, SHA-256 backup audits (strictly read-only — never deletes backup files on failure), secret redaction (`AIza...`, `Bearer`, `password=`), `StatFs` storage checks, AI command health, and Keystore verification.
7. **Honest Project Cost & Time Estimator**
   - Separates developer charges (with optional profit margin) from third-party/publishing expenses (client-direct vs pass-through), splits `ONE_TIME`, `MONTHLY` (×12), `ANNUAL`, `USAGE_BASED`, and `OPTIONAL` items, never fabricates unknown prices (`UNKNOWN_VERIFY_REQUIRED`), labels FX verification status honestly, and exports SAF `.md` proposals marked as non-binding estimates.
8. **Least-Privilege Permissions & Honest Capabilities**
   - Manifest declares only `INTERNET` and `ACCESS_NETWORK_STATE` plus `<queries>` for `android.speech.action.RECOGNIZE_SPEECH` (alongside WorkManager's standard merged `WAKE_LOCK` / `RECEIVE_BOOT_COMPLETED` / `FOREGROUND_SERVICE` entries for `StudioHealthWorker`); uses Android SAF for all file exports and clearly discloses `NOT_SUPPORTED` status for on-device client APK compilation on mobile devices.
9. **Complete Brand Identity & Independent Client App Scaffolding**
   - **GJ App Studio** (`"Ideas to Independent Apps."`) ships an original light-theme vector brand emblem (`ic_gj_studio_logo.xml`), synchronized adaptive launcher XML + mipmap PNG assets across all densities, a Botanical-Tech Light `StudioSplashScreen`, and `"Made by Ghulam Jillani"` attribution without altering existing `studio_core_private.db` / `studio_core_backup_v1` compatibility identifiers.
   - Scaffolded client Android applications receive their own `AppDatabaseHelper.kt` (`SQLiteOpenHelper`), `LocalSchema.kt`, `database/schema.sql`, and custom `ic_client_app.xml` icon so every exported client project operates cleanly and independently.
10. **Play-Policy-Safe Non-Executable Live Config & Network Security**
   - Added `StudioLiveConfigStore` for lightweight schema-v1 JSON updates (welcome notice, `#RRGGBB` accent hex, Dashboard toggles, Estimator default tier, advisory APK version alerts) synced via HTTPS or SAF JSON with zero dynamic code loading (DCL).
   - Added `res/xml/network_security_config.xml` (`cleartextTrafficPermitted="false"` globally, `localhost`/`127.0.0.1` permitted strictly for local Ollama) and explicit exclusions for `studio_core_private.db`, `studio_secret_vault.xml`, and `diagnostics/` in backup XML rules.
