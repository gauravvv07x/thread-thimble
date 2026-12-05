# Android (APK) build

The web app is wrapped in a native Android shell with Capacitor.

## Requirements (installed in the sandbox, no root needed)

- JDK 17 → `/home/user/tools/jdk-17.0.21.1+2`
- Android SDK → `/home/user/android-sdk` (platform-tools, platforms;android-34, build-tools;34.0.0)

```bash
export JAVA_HOME=/home/user/tools/jdk-17.0.21.1+2
export ANDROID_HOME=/home/user/android-sdk
export ANDROID_SDK_ROOT=$ANDROID_HOME
export PATH=$JAVA_HOME/bin:$PATH
```

## Build

```bash
pnpm build          # web assets -> dist/
pnpm android:apk    # cap sync + gradle assembleRelease
```

Outputs:

- Signed release: `android/app/build/outputs/apk/release/app-release.apk`
- Debug: `android/app/build/outputs/apk/debug/app-debug.apk`
- Convenient copies: `apk/thread-thimble-1.0.apk`, `apk/thread-thimble-1.0-debug.apk`

## Signing

Self-signed keystore: `android/app-release.keystore` (alias `atelier`, password `atelier1234`).
Override with env vars: `ATELIER_KEYSTORE`, `ATELIER_KEYSTORE_PASSWORD`, `ATELIER_KEY_ALIAS`, `ATELIER_KEY_PASSWORD`.
Use a real keystore before publishing to Play Store.

## Install

```bash
adb install -r apk/thread-thimble-1.0.apk
```
