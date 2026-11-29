# TimiSight — Mobile App

The explorer experience for [TimiSight](../README.md): scan physical NFC flowers around Timișoara, build your collection, read the stories behind the city's landmarks, and earn points for perks.

## 📥 Download the app (Android)

**[Download the latest APK](https://expo.dev/artifacts/eas/8NWiWETMDxtfYdqbl92_MH-KaztCDxGQe0HIkNz4R2s.apk)** — install it on any Android device and it runs standalone (no cable, no dev server).

Prefer a QR code? Open the **[install page](https://expo.dev/accounts/christalknights-team/projects/timisight/builds/532a4779-90a9-4d54-9353-e8a2a5863e5f)** and scan the QR / tap **Install** — no Expo account needed.

Installing on the device: tap the downloaded `.apk`; Android will prompt you to **allow installs from this source** (one-time toggle), then the install completes and the app icon appears. Testers do **not** need an Expo account.

> Both links point at one specific build. A new build gets a new URL, so after rebuilding you'll need to update the two links above — or just use [Build it yourself](#build-it-yourself) below, which never goes stale.

## Tech stack

- **Expo SDK 58** / **React Native 0.88** with **React 19**
- **TypeScript**
- **Expo Router** — file-based navigation (routes live in `src/app/`)
- **expo-auth-session** + **expo-secure-store** — authentication and secure token storage
- **react-native-reanimated** + **react-native-gesture-handler** — animated educational popups
- **expo-image**, **@expo/ui**, **expo-glass-effect**, **expo-symbols** — UI
- **@react-native-async-storage/async-storage** — local persistence

## Project structure

```
src/
  app/            # Screens (Expo Router). Every file is a route; _layout.tsx defines navigators.
    (tabs)/       # Main tabbed UI: home, places, leaderboard, shop, account
    place/        # Place detail screens
    login.tsx
  components/     # Reusable UI components
  hooks/          # Custom hooks
  lib/            # Clients, helpers, API
  constants/      # Shared constants
```

Keep non-route code (components, hooks, utils) **outside** `src/app/`.

## Prerequisites

- [Node.js](https://nodejs.org) (LTS)
- The Expo tooling is used via `npx` — no global install required.
- For features with native modules (e.g. NFC), you need a **development build** rather than Expo Go.

## Getting started

Install dependencies:

```bash
npm install
```

Start the dev server:

```bash
npx expo start
```

From the Expo dev server you can open the app in:

- a [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- an [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- an [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go) (limited — bundled native modules only)

Run directly on a device/simulator:

```bash
npx expo run:android
npx expo run:ios
```

## Adding dependencies

Always install packages through Expo so it resolves SDK-compatible versions:

```bash
npx expo install <package>
```

## Checks

Run both before considering a change done:

```bash
npx expo lint      # lint
npx tsc --noEmit   # typecheck
```

Diagnose dependency/config issues:

```bash
npx expo-doctor
npx expo install --fix
```

## Native configuration

If `ios/` and `android/` directories don't exist, they're generated (Continuous Native Generation). Don't create or edit them by hand — configure native behavior in `app.json` and config plugins.

## Build it yourself

Two ways to produce the APK: the EAS cloud build (recommended — no local Android toolchain)
or a local Gradle build.

### Cloud build (EAS)

Builds and signing run on Expo's servers; EAS generates and stores the keystore for you.

```bash
npm install --global eas-cli      # or use `npx eas-cli@latest` in place of `eas`
eas login
eas build --platform android --profile preview   # installable APK
eas build:list --platform android --limit 1       # status + download link
```

Build profiles live in `eas.json`: **`preview`** → installable APK, **`production`** →
store-ready AAB for Google Play, **`development`** → debug build with `expo-dev-client`.

> A cloud builder can't read local `.env`, so the app's env vars must be registered on EAS
> first — see [Environment variables](#environment-variables) below.

### Local production build (Gradle)

Needs the Android SDK + JDK installed. Produces an APK signed with your **local debug
keystore** (different fingerprint than the EAS one — see the Google Maps note below). Reads
`.env` directly, so no EAS env-var setup is needed.

```bash
# Expo wrapper — generates native dirs (CNG) and builds a release APK
npx expo run:android --variant release

# …or drive Gradle directly (run `npx expo prebuild --platform android` first if android/ is missing)
cd android && ./gradlew assembleRelease
```

The APK lands at `android/app/build/outputs/apk/release/app-release.apk`.

## Environment variables

The app reads these from local `.env` (gitignored; copy `.env.example` and fill it in). They
are all public client-side values. For a **cloud build**, register them on EAS once (plaintext,
scoped to `preview` + `production`):

| Variable | Used by |
| --- | --- |
| `EXPO_PUBLIC_SUPABASE_URL` | Supabase client (`src/lib/supabase.ts`) |
| `EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase client |
| `GOOGLE_MAPS_ANDROID_API_KEY` | `expo-maps`, read at build time by `app.config.js` |

```bash
eas env:set --name EXPO_PUBLIC_SUPABASE_URL --value "<url>" \
  --visibility plaintext --environment production --environment preview
# repeat for the other two, then verify:
eas env:list preview
```

The Auth0 domain/clientId are **not** secrets — they're committed in `app.json`
(`expo.extra.auth0`) and travel with every build automatically.

## Deployment notes & gotchas

- **Google Maps key is signature-restricted.** The Maps key should be restricted in Google
  Cloud Console to package `com.anonymous.timisight` **+ a signing SHA-1**. Each keystore has
  its own SHA-1, so a build signed by a *different* keystore (EAS cloud vs. local debug vs. a
  teammate's) shows a **blank map** until that keystore's SHA-1 is added to the key's allowed
  list. Find the EAS fingerprint under **Project → Credentials → Android** on expo.dev; find a
  local one with `keytool -list -v -keystore <path>`. The app degrades gracefully without a
  key (the `hasGoogleMapsKey` flag in `app.config.js` prevents a crash).
- **Auth0 callback URLs.** Login/logout use the `timisight://redirect` deep link, which must
  be in the Auth0 dashboard's Allowed Callback / Allowed Logout lists. See
  `.agents/tasks/auth0-callback-urls.md` for the exact values.
- **NFC deep links** encode `timisight://f/<id>`. The `timisight` scheme is registered into
  the native manifest automatically from `app.json` (`expo.scheme`), so tags open the app in
  any signed build with no extra config.
- **Story videos are bundled**, not streamed — the four `.mp4` files in `assets/videos/`
  (~90 MB) are compiled into the APK and play offline. Add one by dropping the file in
  `assets/videos/` and mapping it in `FLOWER_VIDEOS` (`src/constants/flowers.ts`).

Docs: <https://docs.expo.dev/eas/>
