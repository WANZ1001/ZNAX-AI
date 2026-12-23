# ZNAX AI Android starter

A simple Android WebView app with a neon-dark chat UI that calls the Gemini API directly.

## Build APK
1. Open this project in Android Studio.
2. Let Gradle sync.
3. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. APK output is usually `app/build/outputs/apk/debug/app-debug.apk`.

## Important
- The app asks for the Gemini API key in its UI; do not hardcode a private key into source or share an APK with your key filled in.
- The key is stored in session storage for the current WebView session.
- API availability, model names, quota, and billing depend on your Google AI Studio account. If a model returns 404, choose a currently supported model from AI Studio docs.
- This starter app is not a secure public multi-user service: direct client-side API calls expose the key to anyone inspecting their own app/session. For a public app, use a backend proxy with authentication and rate limits.
