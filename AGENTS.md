# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

CloudPG is a **Flutter mobile app** (Android/iOS) for PG/hostel management. The backend API is external (hosted on AWS) and not part of this repo. See `README.md` for product details.

### Flutter SDK version

This project requires **Flutter 1.22.6** (Dart 2.10.5). It is incompatible with Flutter 2.x+ because several dependencies (`date_range_picker`, `charts_flutter`, `flutter_range_slider`) use old `TextTheme` getters (`body1`, `body2`, `subhead`, `display1`) that were removed in Flutter 2.x. The Flutter SDK is installed at `/opt/flutter`.

### Java version

Gradle 4.10.2 (used by the Android build) requires **Java 11** — Java 21 (the system default) is too new. Always set `JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64` before running Gradle/build commands.

### Environment variables

These must be set (already in `~/.bashrc`):

```
export PATH="/opt/flutter/bin:/opt/android-sdk/cmdline-tools/latest/bin:/opt/android-sdk/platform-tools:$PATH"
export ANDROID_SDK_ROOT=/opt/android-sdk
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export PATH="$JAVA_HOME/bin:$PATH"
```

### Key commands

| Task | Command |
|---|---|
| Install deps | `flutter pub get` |
| Lint/analyze | `flutter analyze` |
| Run tests | `flutter test` |
| Build debug APK | `flutter build apk --debug` |

### Known issues

- `flutter analyze` reports 14 **info**-level issues (deprecated API usage, unused imports). These are pre-existing and not errors.
- `flutter test` runs the default template widget test (`test/widget_test.dart`) which fails because it tests a counter app, not the actual CloudPG app. This is a known stale test in the repository.
- `flutter build apk --debug` takes ~2 minutes on first run (Gradle download + build). Subsequent builds are faster.
- The Android embedding v1 deprecation warning is expected; the project has not been migrated to v2.
- This is a mobile-only app — there is no web build target.
