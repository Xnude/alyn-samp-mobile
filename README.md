# Alyn SA-MP Mobile — v17.x (buildable on GitHub Actions)

Snapshot of the **last 17.x-era source** of Alyn SA-MP Mobile (March 2025):
the classic Java launcher plus the native C++ SA-MP client
(`app/src/main/cpp/Alyn_SAMPMOBILE`) that hooks `libGTASA.so`
(GTA:SA Android **2.10** only).

Released publicly and for free by the author. If you paid someone for
this source, you got scammed.

## Building (GitHub Actions)

Every push to `main`/`master` builds the debug APK automatically
(see `.github/workflows/build.yml`). The APK artifact is named
`alyn-sampmobile-debug` and kept for 14 days.

Build tools (pinned by the project):
- JDK 17, Android SDK 35, NDK **25.1.8937393**, CMake 3.22.1
- Gradle 8.13 (wrapper), AGP 8.8.0
- ABIs: `armeabi-v7a` + `arm64-v8a`

To build locally: Android Studio, JDK 17, Android SDK 35, NDK
25.1.8937393, CMake — then `./gradlew assembleDebug`.

## What was removed before this repo was created

**1. GTA: San Andreas game files (Rockstar, copyrighted) — NOT in this repo.**
The original zip bundled Rockstar's game binaries and data. Those are
NOT redistributable and are excluded here on purpose:

- `app/src/main/jniLibs/*/libGTASA.so` — the GTA:SA Android game
  library (2.10 only). The client hooks this at runtime.
- `app/src/main/assets/data/` — `mainV1.scm`, `scriptv1.img`,
  `handling.cfg`, etc.
- `app/src/main/assets/Text/` — `*.gxt` game text files.
- `app/src/main/assets/Fonts/` — GTA fonts.
- `app/src/main/assets/audio/` — GTA audio.
- `app/src/main/assets/Textures/` — GTA font textures.
- `app/src/main/assets/images/RockstarIntro.png` + hex-named PNGs.

**To make the APK actually run, add these files yourself from your own
legally-owned GTA: San Andreas Android 2.10 installation** — copy
`libGTASA.so` into `app/src/main/jniLibs/<abi>/` and the data files
into the matching `app/src/main/assets/` folders (see `.gitignore`
for the exact paths). The CI build succeeds without them, but the
resulting APK will not run until they are added.

**2. Firebase (no `google-services.json`).**
The original source had the signing keystore, `google-services.json`
(Firebase/Crashlytics config) and AppLovin keys removed by the author.
This repo additionally removes the Firebase plugins and dependencies
from `app/build.gradle` / `settings.gradle` and the one
`FirebaseCrashlytics` call in `UI.java`, so the build works with no
Firebase config at all. The native `Crashlytics.h` API is header-only
and loads the library dynamically at runtime, so the C++ code is
unaffected. If you want Crashlytics back, add your own
`google-services.json` and restore the plugins/dependencies.

**3. AppLovin SDK key** — still the `YOUR_APPLOVIN_SDK_KEY` /
`YOUR_AD_UNIT_ID` placeholders from the author's release. The SDK
compiles fine; ads simply won't serve until you put in your own key.

## Notes

- `app/build.gradle` still says `versionName "17.0"` — the 17.1 bump
  was never committed; this is the final state of the 17.x line before
  the launcher was rewritten.
- Release builds are **unsigned** (no keystore in the repo). Set up
  your own signing for release builds.
- Study it, learn from it, build something better.
