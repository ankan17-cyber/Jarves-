# JARVIS Android starter project

This is an Android Studio Kotlin project for a foreground voice assistant.

## What it implements
- On-device Porcupine wake-word detection for the built-in **“Jarvis”** keyword.
- Android speech recognition after wake-word detection (Bengali/English language detection depends on the device's speech service).
- OpenAI chat response generation and Android Text-to-Speech playback.
- Foreground microphone service with a persistent notification and a Stop control in the app.

## Required setup
1. Install Android Studio (current stable) and open this folder.
2. Let Gradle sync. The project uses Maven Central dependencies.
3. Create a Picovoice account at https://console.picovoice.ai/ and copy your AccessKey.
4. Create an OpenAI API key at https://platform.openai.com/api-keys and ensure API billing/usage is enabled.
5. Build and install the debug APK from Android Studio: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. Open JARVIS, paste both keys, save, grant microphone and notification permissions, then Start JARVIS.

## Important limitations / security
- This is source code, not a prebuilt or signed APK. It must be built in Android Studio.
- The built-in wake word is **“Jarvis”**, not the exact two-word phrase “Hey Jarvis”. Say “Jarvis”.
- Android may stop microphone foreground services due to battery policy, OEM restrictions, or permission changes. Android 14+ requires microphone foreground-service permission and a visible notification. Start listening while the app is visible.
- Speech recognition quality and Bengali/English auto-detection depend on the speech-recognition provider installed on the phone.
- The OpenAI key is stored locally in app preferences, but direct API calls from a mobile app expose the key to anyone who can inspect the app/device. For a production release, route requests through your own authenticated backend and never ship a permanent secret in the APK.
- This starter does not implement arbitrary phone control, background SMS/calls, or internet search tools. Those require separate Android intents, permissions, and/or backend tools.
- Review API usage charges and Picovoice plan limits before use.

## Build troubleshooting
If Gradle reports that a dependency version is unavailable, use the current Porcupine Android version listed at https://picovoice.ai/docs/api/porcupine-android/ and sync again.
