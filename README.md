# Dokan Khata

Dokan Khata is a native Android point-of-sale and due-ledger app for small shops
("dokan" = shop, "khata" = ledger). It covers sales, customer credit ("due") tracking,
supplier payables, inventory, barcode-based product lookup, receipt printing, and
reporting — fully offline, with no backend server or cloud database.

## Overview

The app is built with Kotlin and Jetpack Compose, following an MVVM architecture with a
Room-backed local data layer. There is no network access: every feature — sales,
customer and supplier ledgers, inventory, reports, and backup/restore — operates
entirely against an on-device SQLite database managed by Room. Data leaves the device
only when the user explicitly shares a receipt, a printed label sheet, or a backup file.

## Key features

- **Sales (POS):** cart-based checkout with product search, barcode scan-to-add
  (camera and hardware keyboard-wedge scanners), per-sale discount, split cash/due
  payment, and an optional linked customer for due-on-credit sales.
- **Customers:** customer directory with search, due balance tracking, due
  payment/due-given recording, a WhatsApp due-reminder action, and transaction history
  per customer.
- **Suppliers:** supplier directory with payable balance tracking and payment recording.
- **Products:** catalog with category filtering, low-stock indicators, profit-margin
  calculation, barcode/SKU fields, and barcode generation.
- **Payments:** a unified register of due-received, due-given, and supplier-payment
  transactions, with search and filter, plus a quick-collect terminal restricted to
  customers who currently have a due balance.
- **Barcode support:** camera scanning (CameraX + ML Kit), a hardware keyboard-wedge
  scanner listener for USB/Bluetooth scanner guns, barcode value generation, and
  printable barcode label sheets (1/4/8/12/16 labels per sheet) rendered via ZXing and
  exported as PDF.
- **Receipts:** a generated cash-memo/receipt view after each sale, shareable via
  WhatsApp, SMS, the Android Sharesheet, or printed via the Android Print Framework.
- **Reports:** sales, due-collection, and supplier-payable summaries, including a
  7-day sales trend chart; printable as a PDF.
- **Backup/restore:** full-database export/import to a JSON file chosen via the
  Storage Access Framework, including a warning that import fully overwrites existing
  data.
- **Settings:** store profile, language (Bengali/English), theme, and sound
  preferences, persisted via DataStore and Room.
- **Bilingual UI:** Bengali and English string resources, with Bengali-digit number
  formatting and South Asian (lakh/crore) currency grouping.

## Technology stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose, Material 3 |
| Architecture | MVVM (ViewModel + StateFlow), Navigation Compose |
| Dependency injection | Hilt |
| Local persistence | Room (SQLite), DataStore Preferences |
| Async | Kotlin Coroutines & Flow |
| Barcode scanning | CameraX, ML Kit Barcode Scanning |
| Barcode/label rendering | ZXing |
| PDF generation & printing | Android Graphics `PdfDocument`, Android Print Framework |
| Testing | JUnit, Robolectric, Truth, AndroidX Arch Core Testing, in-memory Room |
| Build | Gradle (Kotlin DSL), version catalog (`gradle/libs.versions.toml`) |

No backend, cloud database, or network SDK is part of this project — there is no
server-side component to document.

## System architecture

```mermaid
graph TD
    UI["Jetpack Compose Screens<br/>(presentation/*)"] --> VM["ViewModels<br/>(StateFlow)"]
    VM --> REPO["Repository Interfaces<br/>(domain/repository)"]
    REPO --> IMPL["Repository Implementations<br/>(data/repository)"]
    IMPL --> ROOM["Room Database<br/>(SQLite, data/local)"]
    IMPL --> DS["DataStore Preferences<br/>(app settings)"]
    VM --> CORE["core/*<br/>formatters, barcode, printing, backup"]
    CORE --> FS["Device filesystem / Print Framework / Sharesheet"]
    DI["Hilt DI Graph (di/*)"] -.provides.-> VM
    DI -.provides.-> IMPL
```

Each Compose screen under `presentation/` is paired with a Hilt-injected ViewModel that
exposes a single `StateFlow` of UI state, combining one or more repository Flows.
Repositories are the only layer that touches Room directly; ViewModels and screens never
issue SQL or reference Room types.

## Project structure

```
app/src/main/java/com/dokankhata/app/
  data/
    local/
      dao/          Room DAOs (one per entity, plus dashboard/report queries)
      database/     DokanKhataDatabase, type converters
      datastore/    AppSettingsDataStore (language/theme/sound)
      entities/     Room entities (Customer, Supplier, Product, Transaction, ...)
    repository/     Repository implementations + entity<->domain mappers
  domain/
    model/          Plain Kotlin domain models and enums
    repository/     Repository interfaces (what ViewModels depend on)
  presentation/
    dashboard/, customers/, customer_details/, sales/, payments/,
    suppliers/, products/, reports/, settings/
                    One package per screen: ViewModel + Composable screen
    navigation/     Navigation Compose graph and destinations
    theme/          Material 3 theme, color palette, typography
    components/     Shared composables (cards, search bar, barcode scanner overlay, ...)
  core/
    utils/          Currency/date formatters, WhatsApp reminder intent builder
    barcode/        Barcode generation, scan resolution, hardware scanner listener
    printing/       Receipt text generation, PDF generation, Android print integration
    backup/         JSON backup/restore codec
  di/               Hilt modules (database, repositories)
```

## Application workflow

1. **Dashboard** shows today's sales, cash collected, total receivable due, total
   supplier payable, a 7-day sales trend, top-due customers, and recent transactions.
2. A sale is built in **Sales (POS)** by searching or scanning products into a cart,
   optionally attaching a customer, applying a discount, and splitting the total
   between cash and due. Completing the sale atomically creates the transaction and
   its line items, decrements product stock, and updates the customer's due balance in
   a single Room transaction.
3. **Payments** and **Customer Detail** record due collected from or given to a
   customer; **Suppliers** records payments made to a supplier. All balance updates
   floor at zero and never go negative.
4. **Products** manages the catalog, including barcode assignment and printable
   barcode labels.
5. **Reports** summarizes activity over a period; **Settings** manages store profile,
   preferences, and backup/restore.


## Prerequisites

- Android Studio Ladybug (2024.2.1) or newer
- JDK 17
- Android SDK Platform 36, with Build-Tools matching `compileSdk 36`
- A physical device or emulator running Android 8.0 (API 26) or newer

## Getting started

1. Clone the repository and open it in Android Studio.
2. Let Gradle sync — no additional environment variables are required for a debug
   build (see [Environment configuration](#environment-configuration) below for the
   one optional file).
3. Run the `app` configuration on a device or emulator, or build from the command
   line:

   ```bash
   ./gradlew assembleDebug
   ```

   The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## Environment configuration

This app has no server, API, or cloud service integration, so there is no `.env` file
or runtime environment variables to configure. The only optional local configuration
file is `keystore.properties`, used solely for release signing (see
[Release signing](#release-signing)); it is never required for debug builds or for
running the app.

An example is provided at [`keystore.properties.example`](keystore.properties.example)
— copy it to `keystore.properties` in the project root and fill in real values only
when producing a signed release build.

## Database setup

The app uses [Room](https://developer.android.com/training/data-storage/room) as its
only persistence layer — there is no external or cloud database to provision. The
SQLite database file (`dokan_khata.db`) is created automatically on first launch
inside the app's private storage; no manual setup, migration tool, or seed script is
required to run the app.

Room is configured with `exportSchema = true`; schema snapshots are written to
`app/schemas/` and are committed to the repository so schema history is reviewable.
See the entity files under `data/local/entities/` and `data/local/database/` for the
full schema.

**Never use destructive fallback for this database.** It holds a shopkeeper's
financial ledger; silently wiping it on a schema change would be a serious data-loss
bug. Every schema change must:

1. Bump `version` in `DokanKhataDatabase.kt`.
2. Add a real `Migration` object (create `data/local/migrations/` if it does not yet
   exist).
3. Register it via `.addMigrations(...)` in `di/DatabaseModule.kt`.

## Authentication and authorization

This app has no concept of user accounts, login, or remote authorization — it is a
single-user, on-device tool, and any Android user with access to the unlocked device
has full access to the app's data. If multi-user or remote access control is ever
required, it would need to be designed and added; it is not present today.

## Security considerations

- **No network permission is requested.** The app does not declare
  `android.permission.INTERNET` and makes no network calls; all data stays on-device
  unless the user explicitly shares a receipt, label sheet, or backup file.
- **Money is stored as integer minor units** (e.g. poisha, not floating-point taka)
  throughout the data layer to avoid rounding/precision bugs in financial calculations.
- **No secrets are stored in the app or repository.** Release signing credentials live
  only in a local, git-ignored `keystore.properties` file (see below) and are never
  committed.
- **Backup files are plain JSON** written to a location the user chooses via the
  Storage Access Framework. They are not encrypted; anyone with access to the exported
  file can read its contents (customer names, phone numbers, amounts). Treat exported
  backup files as sensitive and share them only with trusted parties.
- **ProGuard/R8 is enabled for release builds** (see `app/proguard-rules.pro`), with
  explicit keep rules for Room, Hilt, ML Kit, and ZXing.

## Release signing

No signing passwords or key material are present anywhere in this repository. To
produce a signed release build:

1. Generate a keystore (skip if you already have one):

   ```bash
   keytool -genkey -v -keystore dokankhata-release.keystore \
     -alias dokankhata -keyalg RSA -keysize 2048 -validity 10000
   ```

2. Copy [`keystore.properties.example`](keystore.properties.example) to
   `keystore.properties` in the project root (same level as `settings.gradle.kts`).
   This file is git-ignored and must never be committed:

   ```properties
   storeFile=/absolute/path/to/dokankhata-release.keystore
   storePassword=your-store-password
   keyAlias=dokankhata
   keyPassword=your-key-password
   ```

3. Build the release artifact:

   ```bash
   ./gradlew assembleRelease
   ./gradlew bundleRelease   # produces the AAB for Play Store submission
   ```

   Without `keystore.properties`, release builds still compile but are left unsigned.

## Development and testing

```bash
# Debug build
./gradlew assembleDebug

# Unit tests (JVM + Robolectric, including in-memory Room repository tests)
./gradlew testDebugUnitTest

# Release build (requires keystore.properties — see above)
./gradlew assembleRelease
```

## Minimum SDK

`minSdk` is 26 (Android 8.0), chosen for broad device coverage and because the app
relies directly on notification channels (low-stock and due-reminder alerts) and
`java.time` (backed by core library desugaring for compatibility below API 26's native
support).

## Contributing

1. Fork the repository and create a feature branch.
2. Keep changes scoped — one feature or fix per pull request.
3. Add or update unit tests for any change to business logic
   (`data/repository`, `core/utils`, `core/barcode`, `core/printing`, `core/backup`).
4. Run `./gradlew testDebugUnitTest` and `./gradlew assembleDebug` before opening a
   pull request.
5. Describe the change and its motivation clearly in the pull request description.

## License

No license file is currently present in this repository. Add a `LICENSE` file at the
repository root and update this section before publishing, or omit this section
entirely if the project is intended to remain unlicensed/all-rights-reserved.
