# Lumi Launcher — Beta 0.1.0

Lumi Launcher is a Pixel-inspired Android launcher based on the supplied Material Launcher source project.

## Included in this first branded source package
- Android app label and visible launcher branding changed to **Lumi Launcher**.
- First-run welcome screen displays a beta notice explaining that bugs may occur.
- About page credits **HyperTech** as creator and **KyyrickTech 🌲🥶** as inspiration.
- Existing launcher implementation is retained, including its current home-screen grid and widget placement/resizing code.
- Version updated to `0.1.0-beta` (versionCode 34).

## Build
This is a native Android Gradle/Kotlin project (not an Expo project). Open the project in Android Studio or upload the ZIP to a builder that explicitly supports native Gradle Android projects.

## Important implementation notes
- The existing first-run flow already includes selection of up to four home-screen apps.
- The complete new onboarding choice between “all apps on the home screen” and “choose four apps”, plus a guided Android default-launcher/permission flow, still needs implementation and device testing. This package does not claim those unfinished steps are complete.
- Android permissions must be requested only when a corresponding feature needs them; the launcher should not request SMS access unless a real feature requires it.
- The original application ID `com.kyy.launcher` is intentionally retained to avoid breaking existing app data and upgrade compatibility.
