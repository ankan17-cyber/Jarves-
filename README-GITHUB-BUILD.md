# JARVIS Android — GitHub build package

## Repository layout

Upload the contents of this package to the **root of your GitHub repository**.
Keep the `.github` folder and the `JarvisAndroid` folder at the repository root.

The workflow is stored at:
`.github/workflows/android-apk.yml`

The Android project is stored at:
`JarvisAndroid/`

Do not upload this package as a ZIP and expect GitHub Actions to run the workflow inside it.
Extract it first, then upload/commit the extracted folders and files.

## Build the APK

1. Commit the extracted package contents to the `main` branch.
2. Open the repository's **Actions** tab.
3. Select **Build JARVIS APK**.
4. Select **Run workflow**.
5. When the run succeeds, open the run and download the
   `JARVIS-Android-APK` artifact.

The workflow uses Java 17, Gradle 8.9, and Android SDK platform 35.
The Android module sets both Java and Kotlin bytecode targets to 17 to address
the mismatch shown in the supplied GitHub Actions log.

## Required API keys

The app requires a Picovoice AccessKey for the Jarvis wake word and an OpenAI API
key for AI responses. Enter them in the app; do not commit API keys to GitHub.

## Important limitations

This package is corrected for the specific Java 1.8 vs Kotlin 17 build error and
avoids the failing `android-actions/setup-android@v3` setup step by using the
Android SDK preinstalled on GitHub-hosted Ubuntu runners.

A successful build has not been run in this environment. Other dependency,
SDK, API, device-permission, or runtime issues may still need correction after
the first CI run. The OpenAI key is stored on-device and direct mobile API use
is not recommended for a production app; use an authenticated backend instead.
