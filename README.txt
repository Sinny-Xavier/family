# Family Birthdays — app package

This package contains:
- `web/`: installable Progressive Web App (PWA) files.
- `android/`: Android Studio project source for a simple native Android WebView wrapper.

## Browser / Android install (PWA)
1. Put the contents of `web/` on a secure website (HTTPS), such as your own web hosting.
2. Open the website in Chrome on Android.
3. Use Chrome's menu → Install app (or Add to Home screen).
4. On a computer, open the hosted page in Chrome/Edge.

The PWA caches the app shell for offline reopening. The app's family data is stored locally in the browser on each device. Use the app's **Backup and restore** section to move data between devices.

## Build the Android APK
1. Open the `android/` folder in Android Studio.
2. Allow Gradle sync and install the Android SDK platform/build tools requested by Android Studio.
3. Choose Build → Build Bundle(s) / APK(s) → Build APK(s).
4. Android Studio will create the APK under `android/app/build/outputs/apk/debug/`.

This environment has prepared the Android project source but has not compiled or signed an APK. A release APK for distribution would need a signing key and a release build.

## Important data note
The original family entries and gift history are preserved in `index.html`. Existing data in a browser's local storage is device/browser-specific. Before changing devices or browsers, open the app and use **Backup and restore → Copy backup** or **Download offline copy**.
