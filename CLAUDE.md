# CLAUDE.md — StayAlive Android App

## Project Overview

**StayAlive** is an Android assassination-game application. Players are assigned a secret target to "kill" by scanning that target's personal QR code. When a kill is confirmed, the hunter inherits the dead target's next target, the kill chain continues, and the killer earns points (killings counter) and in-game money. The app supports user authentication, a news feed, events, and a Material Design navigation drawer.

- **Package name:** `com.alisher.android.stayalive`
- **Language:** Java
- **Platform:** Android
- **Backend:** Parse SDK (Backend-as-a-Service)
- **Min SDK:** 15 (Android 4.0.3+) / Target & Compile SDK: 23 (Android 6.0)
- **Build system:** Gradle (wrapper v2.9, Android Gradle plugin 1.3.0)

---

## Repository Layout

```
StayAlive/
├── app/
│   ├── libs/                        # Bundled JARs (Parse, Bolts)
│   ├── proguard-rules.pro
│   ├── build.gradle                 # App-level Gradle config
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml  # Permissions + activity declarations
│       │   ├── java/com/alisher/android/stayalive/
│       │   │   ├── SplashActivity.java
│       │   │   ├── MainActivity.java
│       │   │   ├── LoginActivity.java
│       │   │   ├── RegisterActivity.java
│       │   │   ├── TargetActivity.java
│       │   │   ├── HunterActivity.java
│       │   │   ├── AboutActivity.java
│       │   │   ├── DeadActivity.java
│       │   │   ├── bar/             # QR/barcode scanner Activities
│       │   │   │   ├── SimpleScannerActivity.java
│       │   │   │   ├── ScannerActivity.java
│       │   │   │   ├── CameraSelectorDialogFragment.java
│       │   │   │   └── FormatSelectorDialogFragment.java
│       │   │   ├── event/           # Events feature
│       │   │   │   ├── Event.java
│       │   │   │   ├── EventActivity.java
│       │   │   │   ├── ShowEvents.java
│       │   │   │   ├── EventAdapter.java
│       │   │   │   └── RecyclerItemClickListener.java
│       │   │   ├── news/            # News feed feature
│       │   │   │   ├── NewsItem.java
│       │   │   │   ├── NewsActivity.java
│       │   │   │   └── NewsAdapter.java
│       │   │   └── parse/com/
│       │   │       └── App.java     # Application class; initialises Parse
│       │   └── res/
│       │       ├── drawable*/       # Icons and images
│       │       ├── layout/          # 23 XML layouts (one per screen/component)
│       │       ├── raw/             # stay.3gp (background video), beep1.mp3
│       │       ├── values/
│       │       │   ├── colors.xml
│       │       │   ├── strings.xml
│       │       │   └── styles.xml
│       │       └── mipmap*/         # Launcher icons
│       ├── test/                    # JUnit unit tests (placeholder only)
│       └── androidTest/             # Instrumented tests (placeholder only)
├── build.gradle                     # Root Gradle config (repositories, classpath)
├── settings.gradle                  # Single-module project (:app)
├── gradle.properties
├── gradlew / gradlew.bat
└── README.md
```

---

## Technology Stack

| Concern | Library / Tool |
|---|---|
| UI framework | Android AppCompat v7:23.1.0, Design:23.1.0 |
| Navigation drawer | MaterialDrawer 4.4.6 (mikepenz) |
| Icons / typefaces | FontAwesome 4.4.0.1, Google Material Typeface 2.2.0.1 |
| Backend / auth | Parse 1.10.3 (JAR in `app/libs/`) + Bolts-android 1.2.1 |
| QR/barcode scanning | ZXing Core 3.2.1, dm7 barcode-scanner 1.8.3 |
| Lists | RecyclerView v7:23.1.1, CardView v7:23.1.1 |
| Unit testing | JUnit 4.12 |
| Dev hot-reload | JRebel for Android (optional plugin, won't break build if absent) |

---

## Building the App

> **Note:** The project uses a very old toolchain (Build Tools 23.0.2). You need Android SDK 23 installed and an appropriate JDK (Java 7 or 8).

```bash
# Assemble a debug APK
./gradlew assembleDebug

# Assemble a release APK (minify is currently disabled)
./gradlew assembleRelease

# Install on a connected device/emulator
./gradlew installDebug
```

The Gradle wrapper (`gradlew`) downloads Gradle 2.9 automatically on first run.

---

## Running Tests

Tests are skeletal placeholders with no real coverage.

```bash
# Unit tests
./gradlew test

# Instrumented tests (requires connected device/emulator)
./gradlew connectedAndroidTest
```

---

## Application Flow

```
SplashActivity (1 s delay)
    └─> LoginActivity  ──[register]──> RegisterActivity
                       ──[login OK]──> MainActivity
                                           ├─ Navigation Drawer
                                           ├─ TargetActivity   (view + kill target via QR)
                                           ├─ HunterActivity   (who is hunting you)
                                           ├─ DeadActivity     (displayed when killed)
                                           ├─ NewsActivity     (news feed)
                                           └─ EventActivity / ShowEvents
```

`SplashActivity` is the launcher (declared with `MAIN` / `LAUNCHER` intent-filter in `AndroidManifest.xml`).

---

## Parse Backend Data Schema

The app uses three Parse collections:

### `_User` (built-in Parse user table)
| Field | Type | Notes |
|---|---|---|
| `username` | String | Login name |
| `email` | String | |
| `icon` | ParseFile | Profile photo |

### `StayAliveUsers`
| Field | Type | Notes |
|---|---|---|
| `user_id` | String | Parse `_User` objectId |
| `hunter_id` | String | objectId of the row whose user is hunting this person |
| `group` | String | Player's group/team |
| `gender` | String | Player's gender |

### `UserAchievements`
| Field | Type | Notes |
|---|---|---|
| `user_id` | String | Parse `_User` objectId |
| `killings` | Number | Total confirmed kills |
| `money` | Number | In-game currency (starts at 0, +50 per kill) |
| `isDead` | Boolean | Set `true` when the player is killed |

---

## Game Kill Logic (`TargetActivity`)

The kill flow after a successful QR scan (`initNewTarget(idToKill)`):

1. Look up the victim's `StayAliveUsers` row to get their `hunter_id`.
2. Look up the current user's `StayAliveUsers` row to get their own row `objectId`.
3. Verify the current user is the legitimate hunter (`targetsHunterId == curUserId`).
4. Mark the victim's `UserAchievements.isDead = true`.
5. After a 2 s `Handler` delay, credit the killer with `victim.killings + 1` kills and +50 money.
6. Re-assign the victim's former next-target so their `hunter_id` points to the killer.
7. Delete the victim's `StayAliveUsers` row.

---

## Key Conventions

### Activity-centric architecture
Business logic lives directly in Activities. There are no ViewModels, repositories, or presenters.

### Navigation Drawer identifiers
Drawer items are identified by integer constants hard-coded in `MainActivity.initializeNavigationDrawer()`:

| ID | Destination |
|---|---|
| 1 | TargetActivity |
| 2 | HunterActivity |
| 3 | NewsActivity |
| 4 | Configuration (stub) |
| 5 | DeadActivity |
| 6 | AboutActivity |
| 7 | Sign out → LoginActivity |
| 8 | EventActivity |

### Extending MainActivity
`TargetActivity` **extends** `MainActivity` (not `AppCompatActivity` directly). This means it inherits the drawer setup; if you add shared behaviour, modify `MainActivity`. Be aware that this creates tight coupling — overriding `onCreate` requires calling `super.onCreate` and then re-setting the content view.

### Parse queries use `findInBackground` / `getInBackground`
All network/database calls go through async Parse callbacks. Avoid blocking the main thread. Error branches (`else {}`) are frequently empty — add logging or user feedback when handling errors.

### RecyclerView adapters
`EventAdapter` and `NewsAdapter` follow the same pattern: a static `ViewHolder`, `onCreateViewHolder` inflates a card layout, `onBindViewHolder` sets text fields.

### Layouts
Each Activity has a corresponding XML layout file in `res/layout/`. Names follow `activity_<name>.xml`. Dialog layouts are named `image_dialog.xml`.

### Colour palette
Primary / accent colour is red `#C62828` (`colorPrimary`). Background is `#e6e3e3`. Defined in `res/values/colors.xml`.

---

## Permissions

Declared in `AndroidManifest.xml`:

| Permission | Purpose |
|---|---|
| `INTERNET` | Parse API calls |
| `ACCESS_NETWORK_STATE` | Parse network checks |
| `GET_ACCOUNTS` | (Unused in current code) |
| `READ_PROFILE` / `READ_CONTACTS` | (Unused in current code) |
| `CAMERA` | QR code scanning |

---

## Known Issues & Technical Debt

1. **Hardcoded Parse credentials** — `App.java:14` contains the Parse App ID and Master Key in plain text. These should be moved to `local.properties` or environment variables and never committed.
2. **Deprecated SDK** — compileSdkVersion 23 and Build Tools 23.0.2 are from 2015. Modern Android development uses SDK 34+ and Kotlin.
3. **No test coverage** — Both test files contain single placeholder assertions.
4. **Deeply nested callbacks** — `TargetActivity.initNewTarget` has 5+ levels of nested `FindCallback` closures. Refactor with chained `Task`/`Promise` (Bolts) or coroutines if modernising.
5. **Empty error handlers** — Many `else {}` blocks swallow exceptions silently.
6. **Mixed Russian/English strings** — `TargetActivity:124` contains a hardcoded Russian string (`"Увы вы никого не убили"`). All user-facing strings should be in `res/values/strings.xml`.
7. **Hardcoded UI values** — Animation offsets (`760, -520`), balance badge (`"100"`), and camera request code (`188`) are inline magic numbers.
8. **`TargetActivity` extends `MainActivity`** — This is an unusual inheritance pattern that couples game logic to navigation setup.
9. **`deadActivity.java` naming** — The file uses lowercase `d`; Java convention requires `DeadActivity.java`. Verify the manifest entry matches.
10. **No CI/CD** — There are no GitHub Actions, Travis CI, or other pipeline configurations.

---

## Development Workflow

1. Work on feature branches; the main branch is `master`.
2. Build with `./gradlew assembleDebug` and test on a device/emulator.
3. For any change touching Parse data, verify against the live Parse dashboard (credentials are in `App.java` — see security note above).
4. When adding a new Activity, declare it in `AndroidManifest.xml` with `android:theme="@style/AppTheme.NoActionBar"` (consistent with all existing activities).
5. When adding a new navigation drawer item, assign a unique integer identifier and add a corresponding `case` in `MainActivity.initializeNavigationDrawer()`.

---

## File Quick-Reference

| File | Purpose |
|---|---|
| `app/src/main/java/.../parse/com/App.java` | Application entry point; Parse initialisation |
| `app/src/main/java/.../SplashActivity.java` | Launcher screen with 1 s delay |
| `app/src/main/java/.../MainActivity.java` | Hub: video background, navigation drawer, profile photo |
| `app/src/main/java/.../TargetActivity.java` | View target info + QR kill flow |
| `app/src/main/java/.../bar/SimpleScannerActivity.java` | ZXing QR scanner; returns result via `onActivityResult` |
| `app/src/main/java/.../event/EventActivity.java` | Event management entry point |
| `app/src/main/java/.../event/ShowEvents.java` | RecyclerView list of events |
| `app/src/main/java/.../news/NewsActivity.java` | RecyclerView news feed |
| `app/src/main/res/raw/stay.3gp` | Background video played in MainActivity |
| `app/src/main/res/raw/beep1.mp3` | Scan confirmation beep |
| `app/src/main/AndroidManifest.xml` | Permissions and activity registry |
| `app/build.gradle` | Dependencies and Android build config |
