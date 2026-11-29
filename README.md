# Leme Money Android App

This is an Android WebView wrapper around the Leme Money app. It keeps the app content inside an Android launcher app and stores app data in the WebView browser storage on the device.

## Build APK using GitHub Actions (phone-only workflow)
1. Create a GitHub account or sign in.
2. Create a new repository named `LemeMoney`.
3. Upload the contents of this ZIP to the repository (not the ZIP itself).
4. Open the repository's **Actions** tab.
5. Select **Build Leme Money APK** and tap **Run workflow** (or wait for the push build).
6. Open the completed workflow run, scroll to **Artifacts**, and download `Leme-Money-APK`.
7. Extract it and install `app-debug.apk` on your Android phone. If prompted, allow installing apps from that source.

This is a debug APK for personal testing, not a Play Store release. No paid service is required for the GitHub Actions build.
