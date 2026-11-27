# Project Architecture — GJ App Studio

## Pattern
Clean **MVVM + Repository** architecture built in **Kotlin + Jetpack Compose + Material 3**, with **WorkManager** background health checks and local crash recovery.

## Layer Breakdown
1. **Core Layer (`com.example.core`)**
   - `security/AppCheckInitializer.kt`: Configures Firebase App Check synchronously before Compose UI renders.
   - `security/KeystoreCryptoManager.kt` & `SecretVaultStore.kt`: Hardware-backed AES-256-GCM encryption for API keys & sealed PIN hash; `PBKDF2WithHmacSHA256` (100k rounds, constant-time compare) for owner PIN/password, recovery answer & one-time recovery code verification; 5-attempt / 30s lockout rate limiting and non-destructive `isLoggedOutSession` state.
   - `diagnostics/StudioCrashHandler.kt`: Idempotent `Thread.UncaughtExceptionHandler` redacting secrets via `StudioDiagnosticsEngine.scrubSensitiveData`, atomically persisting `filesDir/diagnostics/last_crash.json` before delegating to the prior handler.
   - `settings/StudioSettingsRepository.kt`: DataStore Preferences defaulting to `studioName = "GJ App Studio"`, `ThemeMode.LIGHT`, `pinLockEnabled = true`, and `inactivityTimeoutMinutes = 5`, plus language (EN/UR), AI provider config, and backup schedule.
   - `settings/StudioLiveConfigStore.kt`: Schema-v1 non-executable JSON configuration store supporting HTTPS URL sync and SAF JSON import/export (welcome banner notice, `#RRGGBB` accent override, Dashboard toggles, Estimator default tier, advisory APK version alerts) with zero dynamic code loading.
   - `settings/PricingProfileStore.kt`: Local JSON SharedPreferences store persisting customizable developer rates (hourly/daily/fixed phases/QA %/maintenance/margin), currency & USD/PKR FX assumptions, and custom third-party expenses.
   - `i18n/StudioStrings.kt`: Bilingual English & Urdu string dictionary driving `LocalLayoutDirection` (LTR/RTL) across all 15 drawer sections, Settings, and Diagnostics screens.
   - `network/NetworkStatusObserver.kt`: `ConnectivityManager.NetworkCallback` flow for honest offline/online detection.

2. **Data Layer (`com.example.data`)**
   - `local/Entities.kt`, `Daos.kt`, `StudioDatabase.kt`: Offline-first Room SQLite database (`studio_core_private.db`, **version 3**):
     - Lossless `MIGRATION_1_2` adds `project_estimates` (`SET_NULL` client/project FKs).
     - Lossless `MIGRATION_2_3` appends audit columns (`interpretedTask`, `targetProjectName`, `filesModified`, `testsPerformed`) to `ai_commands` and creates `diagnostic_events`.
     - Includes `EstimateDao`, `DiagnosticDao`, `OpsDao.getBackupsOnce()`, `ProjectTaskDao.observeAll()`, and `ProjectFileDao.observeAllVersions()`.
   - `repository/StudioRepository.kt`: Single source of truth coordinating Room DAOs, `createRequirementDrivenProject`, `saveEstimate`, `FileVersionEntity` commits, `DiagnosticEventEntity` logs, backups, and `AuditLogEntity` entries.

3. **Domain Layer (`com.example.domain`)**
   - `generator/ProjectScaffoldGenerator.kt`: Generates isolated, self-contained Android (Kotlin/Compose/Gradle with `NavigationBar`/`NavigationRail`/`ModalNavigationDrawer`, `ic_client_app.xml`, `AppDatabaseHelper.kt` standalone `SQLiteOpenHelper`, `LocalSchema.kt`, `database/schema.sql`, `gradle-wrapper.properties`, `proguard-rules.pro`, `strings.xml`, and `AppUnitTest.kt`) & Web client codebases.
   - `estimator/EstimatorModels.kt` & `ProjectEstimatorEngine.kt`: Bilingual EN/Urdu requirement parser, transparent separation of developer charges vs third-party/publishing expenses (client-direct vs pass-through), strict `ONE_TIME` / `MONTHLY` (×12) / `ANNUAL` / `USAGE_BASED` / `OPTIONAL` math, non-fabricating `UNKNOWN_VERIFY_REQUIRED` handling, optional read-only official pricing URL & `open.er-api.com` FX verification (`fxStatusDetail`), `Basic`/`Standard`/`Advanced` scope comparisons, and Markdown proposal rendering with explicit non-invoice disclaimers.
   - `ai/AiAgents.kt` & `AiProviderManager.kt`: 10 specialized agents (incl. `AgentRole.UI_UX_PLANNER`) + switchable AI providers (Firebase Gemini, Offline Deterministic EN/UR Engine, Custom Ollama/BYOK) with **word-boundary intent routing**, offline guard for remote endpoints, clarification/approval/suggestion states, scoped edit previews, and audit metadata capture.
   - `qa/ProjectQualityAnalyzer.kt` & `CodeDiffAndSqlTester.kt`: Static syntax, secret-leak, Play Policy permission, DB PK integrity, client fault-isolation checks, LCS line-by-line diff viewer, single-file Kotlin bracket/syntax validator, and real in-memory `SQLiteDatabase` DDL executor (enforced before marking AI commands `COMPLETED`).
   - `diagnostics/StudioDiagnosticsEngine.kt` & `StudioHealthWorker.kt`: Non-destructive 6-category self-diagnostics (crash recovery, SQLite `PRAGMA integrity_check` & schema checks, SHA-256 backup verification without deleting files, `StatFs` storage space, AI command/provider health, Keystore status), secret scrubbing, SAF `.md` report builder, and 12-hour WorkManager `CoroutineWorker`.
   - `ops/BackupAndExportManager.kt`: SAF ZIP project exporter, SHA-256 verified full-Studio backup/restore (clients, projects, files, and estimates), and self-hosted cron monitoring script generator.
   - `api/HttpTesterService.kt`: OkHttp HTTP client for API testing and endpoint health pings.

4. **UI Layer (`com.example.ui`)**
   - `StudioViewModel.kt`: Manages immediate `_settings` StateFlow sync, `liveConfig` sync/import/export, security setup/lock/logout/inactivity checks, requirement-driven project generation, strictly project-scoped `proposeScopedEditForProject` / `applyApprovedScopedEdit` (supporting `UPDATE_THEME_COLOR`, `ADD_UI_COMPONENT`, `FIX_DATABASE_ERROR`, `RUN_DIAGNOSTICS`), `PricingProfileStore` + `ProjectEstimatorEngine` calculations/exports, diagnostics scans/exports, and reactive Room StateFlows.
   - `MainActivity.kt`, `StudioComponents.kt` & `screens/*`: Botanical-Tech Light-themed window (`#F6F9FC` light canvas, balanced slate dark mode `#101926`, `botanicalAmbientBackdrop` across all destinations) launching into `StudioSplashScreen` (`ic_gj_studio_logo.xml`, `"Ideas to Independent Apps."`), followed by first-launch setup or PIN lock, and a `ModalNavigationDrawer` + Top-Right Three-Dot Overflow Menu + `navBackStack` (`top_back_btn` & `BackHandler`) hosting all **15 sections** (`DashboardScreen`, `NewProjectScreen`, `MyApplicationsScreen`, `PendingWorkScreen`, `CompletedWorkScreen`, `ClientsManagerTab`, `ProjectEstimatorScreen`, `ProjectHistoryScreen`, `FinanceManagerTab`, `BackupRecoveryTab`, `BuildAndExportTab`, `TestingAndSecurityScreen`, `StudioHealthDiagnosticsScreen`, `StudioSettingsScreen` + Live Config card, `HelpAndAboutScreen`) plus `ApplicationDetailWorkspaceScreen` for isolated single-app editing.
