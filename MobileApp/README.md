# HELPDESK.AI Mobile App

This folder contains the Expo/React Native client for HELPDESK.AI.

## Prerequisites

- Node.js 20 or newer
- npm 10 or newer
- Expo CLI via `npx expo`
- Android Studio/Android SDK for Android emulator builds, or Xcode for iOS builds on macOS
- A configured Supabase project/API endpoint that matches the backend environment

## Install

```bash
cd MobileApp
npm install
```

## Configure environment

Create a local environment file before starting the app. Do not commit real secrets.

```bash
cp .env.example .env
```

If `.env.example` is not present, create `.env` with the values used by your deployment, for example:

```env
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
EXPO_PUBLIC_API_BASE_URL=http://localhost:8000
```

Use the hosted backend URL instead of `localhost` when testing on a physical device, because the phone cannot reach your computer's loopback address.

## Run locally

Start the Expo development server:

```bash
npm start
```

Then choose a target from the Expo terminal UI:

- press `a` for an Android emulator/device
- press `i` for an iOS simulator (macOS only)
- scan the QR code with Expo Go for quick device testing

## Platform commands

```bash
npm run android   # build/run native Android project
npm run ios       # build/run native iOS project, macOS only
npm run web       # run the app in a browser
```

## Troubleshooting

### Metro bundler cache issues

If screens or dependencies do not refresh correctly, restart Expo with a clean cache:

```bash
npx expo start --clear
```

### Android emulator cannot connect to the API

When the backend is running on the host machine, use Android's host alias instead of localhost:

```env
EXPO_PUBLIC_API_BASE_URL=http://10.0.2.2:8000
```

For a real phone, use the computer's LAN IP address or a deployed HTTPS backend.

### Supabase or API keys are undefined

- Confirm every client-side variable starts with `EXPO_PUBLIC_`.
- Restart the Expo server after changing `.env`.
- Check that `.env` is in the `MobileApp/` directory.

### Native dependency/version errors

Expo SDK 54 expects compatible React Native package versions. Run:

```bash
npx expo doctor
npx expo install --check
```

Then reinstall dependencies if needed:

```bash
rm -rf node_modules package-lock.json
npm install
```

### Blank screen after launch

- Open the Metro/Expo logs first; most runtime errors appear there.
- Verify `EXPO_PUBLIC_API_BASE_URL` points to a reachable backend.
- Confirm Supabase URL/key values are valid for the current environment.

## Production build notes

Use EAS for release builds:

```bash
npx eas build -p android
npx eas build -p ios
```

Before building, verify `app.json`, `eas.json`, app icons, bundle identifiers, and production environment variables.
