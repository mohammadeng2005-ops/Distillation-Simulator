# Distillation Simulator

Arabic RTL equilibrium-stage distillation simulator packaged for Android using Capacitor.

## Build locally
1. Install Node.js 20 and Java 17.
2. Run `npm install`.
3. Run `npx cap add android` (only for the first build).
4. Run `npx cap sync android`.
5. Open the `android` directory in Android Studio or run `cd android && ./gradlew assembleDebug`.

GitHub Actions builds a debug APK on every push to `main` and on manual workflow dispatch. The APK is published as a workflow artifact.

Note: the debug APK is for testing/sideloading and is not a Play Store release build.
