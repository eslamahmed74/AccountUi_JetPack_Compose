## Cursor Cloud specific instructions

### Project overview

Android Jetpack Compose app ("Account UI JetPack Compose") — a single-screen profile/account UI.
Single Gradle module (`app`). No backend, no Docker, no external services.

### Prerequisites (installed by VM setup)

- JDK 17 (`/usr/lib/jvm/java-17-openjdk-amd64`)
- Android SDK at `/opt/android-sdk` (platform 33, build-tools 33.0.2, 30.0.3)

### Environment variables

These are set in `~/.bashrc` and must be present for all Gradle commands:

```
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export ANDROID_HOME=/opt/android-sdk
```

### Key commands

| Task | Command |
|---|---|
| Build debug APK | `./gradlew assembleDebug` |
| Run unit tests | `./gradlew test` |
| Run lint | `./gradlew lint` |
| Full build + test + lint | `./gradlew assembleDebug test lint` |

### Gotchas

- **JDK version**: Gradle 7.5 does **not** support JDK 21+. Must use JDK 17. If the default `java` on PATH is 21, set `JAVA_HOME` explicitly to the JDK 17 path.
- **No emulator**: Instrumented tests (`./gradlew connectedAndroidTest`) require an Android emulator or device, which is not available in the cloud VM. Only host-side unit tests (`./gradlew test`) can run.
- **Lint report**: Written to `app/build/reports/lint-results-debug.html` (and `.txt`/`.xml`).
- **APK output**: `app/build/outputs/apk/debug/app-debug.apk`.
