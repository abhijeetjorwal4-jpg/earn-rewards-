# Play & Earn Android

A Java Android WebView shell for the local `index.html` demo.

## Build APK in Android Studio
1. Open this folder in Android Studio.
2. Let Gradle sync and install the Android SDK Platform 35 if prompted.
3. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Build APK with GitHub Actions
This project includes `.github/workflows/android.yml`. Upload/push the project to a GitHub repository, then open **Actions > Build Play & Earn APK > Run workflow**. After it completes, download the `PlayEarn-debug-apk` artifact.

## Demo limitations
Coins and rewards are demo-only. There is no real-money payment, UPI integration, withdrawal, account backend, or admin approval. Do not advertise real cash rewards until a secure backend, fraud prevention, KYC/tax requirements, and applicable Indian laws have been reviewed.
