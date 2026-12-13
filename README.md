# SHQIP QUIZ – Android project

## Current build
- Single-player, offline-first web app wrapped for Android with Capacitor.
- Uses the generated SHQIP QUIZ eagle logo image (not an emoji).
- Coin rules: +5 correct, -10 hint, -20 skip.
- Explanation appears after an incorrect answer.
- Progress and coins are saved locally on the device.
- The current bundled question bank is the starter bank in `index.html`; it is **not yet 1,000 verified questions**. The app progress target is set to 1,000. Before public release, add and review the complete 1,000-question bank, including explanations and hints.

## Build APK
Requires Node.js LTS, Android Studio, Android SDK and Java JDK supported by your installed Android Gradle Plugin.

1. Extract this folder.
2. Run `npm install`
3. Run `npx cap add android`
4. Run `npx cap sync android`
5. Run `npx cap open android`
6. In Android Studio choose Build > Build Bundle(s) / APK(s) > Build APK(s).

The debug APK is produced under `android/app/build/outputs/apk/debug/`.

## Notes before publishing
- Test on several Android screen sizes and Android versions.
- Add a privacy policy if analytics, accounts, ads or other data collection are introduced.
- For a public release, create a signed release build and protect the signing key.
- This package is source code; an APK has not been compiled in this environment.
