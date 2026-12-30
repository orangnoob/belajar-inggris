# Belajar Inggris Android

Android wrapper for the original Lingo English-learning website.

## Stack
- Kotlin
- Android Gradle Plugin 8.7.3
- Kotlin 2.0.21
- Gradle 8.9
- Java 17
- Android WebView

## Website integrity
The original website is packaged unchanged at `app/src/main/assets/index.html`.
WebView JavaScript and DOM storage are enabled so the existing interactive learning
features and local progress storage continue to work.

## Build
From this directory, with Android SDK installed:

```bash
gradle assembleDebug
gradle assembleRelease
```

CI builds the release APK whenever files under `android/**` change on `main`.
Each successful push creates a versioned GitHub Release and attaches the APK.

Release builds currently use the standard debug signing configuration, matching
the existing KeepLife CI setup. Configure a private, persistent release keystore
before publishing through Google Play.
