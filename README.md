# Runner Android Scaffold

This is a minimal Android Studio project scaffold that loads the web game from `app/src/main/assets/www/index.html` using a WebView.

## How to open & build
1. Open this folder in Android Studio.
2. Android Studio may prompt to add Gradle wrapper files — allow it.
3. Build and run on an emulator or device.

## Where the web game lives
- `app/src/main/assets/www/index.html` — the game's HTML (already placed here).
- You can modify the web files and rebuild.

## Notes
- Minimum SDK set to 21. Adjust `minSdk` in `app/build.gradle` if needed.
- Internet permission is added in the manifest.
