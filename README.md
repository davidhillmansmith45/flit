# FLIT (Android)

Capacitor Android package for **FLIT** — tap to fly, thread the stone pillars.

- **App name:** FLIT  
- **Application ID:** `com.flit.game`  
- **Web assets:** `www/` (static build copied from the FLIT web game)  
- **Native project:** `android/`

This repository is the app package source for Google Play. You still need a Google Play Console developer account ($25 one-time) to publish.

## Prerequisites

- Node.js 20+ (project uses Capacitor 7)
- [Android Studio](https://developer.android.com/studio) (Ladybug / recent stable recommended)
- Android SDK with **API 36** (target/compile SDK) installed via SDK Manager

## Open in Android Studio

```bash
npm install
npx cap sync android
npx cap open android
```

Or open the `android/` folder directly in Android Studio (**File → Open → select `android/`**).

After changing files under `www/`, run `npx cap sync android` before rebuilding.

## Run on a device / emulator

1. Open `android/` in Android Studio  
2. Wait for Gradle sync  
3. Select a device or emulator  
4. Click **Run**

## Generate a signed AAB for Google Play

Do **not** commit keystores or passwords to this repo.

1. In Android Studio: **Build → Generate Signed Bundle / APK…**  
2. Choose **Android App Bundle**  
3. Create a new keystore (or use an existing one) and store it **outside** the repo  
4. Select the **release** build type  
5. Build the `.aab` (output under something like `android/app/release/`)  
6. Upload the AAB in [Google Play Console](https://play.google.com/console) for app `com.flit.game`

CLI alternative (after configuring signing in `android/app/build.gradle` with a local `keystore.properties` that is gitignored):

```bash
cd android
./gradlew bundleRelease
```

## Play Console notes

- A Play Console developer account (**$25** one-time) is still required.  
- Create the app listing with package name **`com.flit.game`**.  
- Provide store listing assets (icon, screenshots, description).  
- Complete content rating, target audience, and data safety forms before production release.  
- This repo does not include signing keys — create and back up your own upload keystore securely.

## Project layout

```
www/                 # Capacitor webDir (game HTML/JS/CSS/art)
android/             # Native Android project
capacitor.config.json
package.json
```

## License / credit

Game content and branding as provided by the FLIT project owner.
