# Thread & Thimble — Atelier Workspace

A shop-management app for tailoring ateliers: orders, customers, measurements, fittings, payments, inventory and expenses — packaged as a native Android app.

Built with React 19 + TypeScript + Vite + Tailwind CSS + shadcn/ui, wrapped for Android with Capacitor.

## Download the APK

**Direct download:** [thread-thimble-1.2.apk](https://github.com/gauravvv07x/thread-thimble/releases/download/v1.2/thread-thimble-1.2.apk)

Release page: https://github.com/gauravvv07x/thread-thimble/releases/tag/v1.2

A copy of the signed APK is also kept in this repository at [`apk/thread-thimble-1.2.apk`](apk/thread-thimble-1.2.apk).

| Detail | Value |
| --- | --- |
| Version | 1.2 |
| Size | ~3.1 MB |
| Package | `app.threadandthimble.atelier` |
| Min SDK | 23 (Android 6.0) |
| Target SDK | 34 (Android 14) |
| Architecture | arm64-v8a, armeabi-v7a, x86, x86_64 (universal) |

### What's new in v1.2

- Customer mobile numbers now use a fixed `+91` prefix with automatic spacing (`98765 43210`).
- Only 10-digit numbers are accepted; shorter input is rejected with a clear message.
- Pasted numbers are normalised — `+91`, `91` and trunk-prefix `0` forms are all cleaned up.
- Existing customers are displayed and edited with the same formatting; WhatsApp sharing always dials the full country code.

### What's new in v1.1

- Fixes the Overview tab on Android: the dashboard grid no longer overflows the viewport, so the floating bottom navigation stays visible and correctly centred.
- Prevents horizontal scrolling across every screen on small phones.
- Adds missing spacing to the payment history rows.
- Uses a notch/safe-area aware viewport so the app renders correctly on notched and gesture-nav devices.

## Installation

### Option 1 — install the APK on your phone

1. Download `thread-thimble-1.2.apk` from the link above (on the phone itself, or download on the desktop and transfer it).
2. Open the downloaded file. Android will ask you to allow installs from this source — tap **Settings → Allow**.
3. Confirm **Install**.
4. Launch **Thread & Thimble** from your app drawer.

If Play Protect warns about an unrecognised developer, choose **Install anyway** — the APK is self-signed, not from the Play Store.

### Option 2 — install with ADB

```bash
adb install -r thread-thimble-1.2.apk
```

### Option 3 — build from source

Requires JDK 17 and the Android SDK (platform-tools, `platforms;android-34`, `build-tools;34.0.0`).

```bash
pnpm install
pnpm build          # web assets -> dist/
pnpm android:apk    # cap sync android + gradlew assembleRelease
```

Output: `android/app/build/outputs/apk/release/app-release.apk`

Gradle picks up the SDK from `ANDROID_HOME` (or `android/local.properties`):

```bash
export JAVA_HOME=$HOME/tools/jdk-17.0.21.1+2
export ANDROID_HOME=$HOME/android-sdk
export ANDROID_SDK_ROOT=$ANDROID_HOME
export PATH=$JAVA_HOME/bin:$PATH
```

### Signing

The release APK is signed with the self-signed keystore `android/app-release.keystore` (alias `atelier`, password `atelier1234`). Override with environment variables for a production keystore:

| Variable | Purpose |
| --- | --- |
| `ATELIER_KEYSTORE` | Path to the keystore file |
| `ATELIER_KEYSTORE_PASSWORD` | Keystore password |
| `ATELIER_KEY_ALIAS` | Key alias |
| `ATELIER_KEY_PASSWORD` | Key password |

## Web version

```bash
pnpm install
pnpm dev --port 4000 --host
```

The dev server binds to all interfaces and allowlists the sandbox preview domains (`e2b.app`, `agent37.app`, `on.boat.dev`).

## Features

- **Overview** — orders, pending work, ready-for-pickup, deliveries today, earnings and outstanding payments
- **Orders** — full order pipeline: Order Received → Cutting → Stitching → Trial → Ready → Delivered, with measurements, fabric, trial and delivery dates, partial payments and status changes
- **Customers** — contact details, addresses, saved measurements and order history
- **Calendar** — upcoming deliveries and trial fittings, with overdue reminders
- **Inventory** — fabrics, thread and supplies with quantities
- **Expenses & reports** — business spending, collections and outstanding balances
- **Payments** — record payments against an order and track remaining balances
- **Settings** — change access PIN, light/dark theme, JSON backup export/restore, clear all data
- **Profile** — owner name, shop name and photo

## Data & privacy

All records are stored locally on the device (`localStorage`). There is no server, no account and no network sync. Use **Settings → Download backup** to export a JSON backup, and **Restore backup** to import it on another device.

## Project layout

```
android/          Capacitor Android native project
apk/              Built APKs kept in the repository
src/              React app source (pages, components, shadcn/ui)
capacitor.config.ts
```

## Tech stack

React 19 · TypeScript · Vite 8 · Tailwind CSS 3 · shadcn/ui · Radix UI · React Router · TanStack Query · Capacitor 6 · Gradle
