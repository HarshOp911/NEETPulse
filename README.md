# NEETPulse CBT — Android APK Build Kit

This bundle contains your full NEETPulse CBT Simulator (with all 3 saved practice sets embedded inside `www/index.html`) wrapped in a ready-to-compile **Capacitor Android** project.

## Option A: Build the APK in the Cloud (No Android Studio Required)
1. Upload this unzipped folder to a new GitHub repository.
2. Open the **Actions** tab on GitHub and click **Build Android APK -> Run workflow**.
3. Wait ~2 minutes and download **NEETPulse-CBT-Android-APK** (`app-debug.apk`) directly to your Android phone!

## Option B: Build the APK Locally (Android Studio / JDK 17 + Android SDK)
```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
Your compiled APK will be output at:
`android/app/build/outputs/apk/debug/app-debug.apk`
