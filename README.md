# BillyTouch — Android prototype

An original Android prototype based on the interaction patterns visible in the three supplied TikTok clips. It recreates several visual interaction types (moving orb, bubble grid, segmented bar, spiral, parallel light lines, concentric ring, branching crack pattern, connected nodes) in a round black display, with touch, simple synthesized beeps and haptic feedback.

This is an independently implemented approximation, not the proprietary Billy firmware, source code, original sound library, or a claim of exact game identity. Original Billy assets/audio require authorized access or permission.

## Build an APK without installing Android Studio

This project includes a GitHub Actions workflow at `.github/workflows/build-apk.yml`.

1. On a computer, create or sign in to a GitHub account.
2. Create a new **private** repository, for example `BillyTouch`.
3. Unzip this project. Upload the **contents** of the `BillyTouchAndroid` folder (including the hidden `.github` folder) to the repository's `main` branch. GitHub's web upload may hide dot-folders; if so, use GitHub Desktop or Git on the computer so `.github/workflows/build-apk.yml` is included.
4. Open the repository on GitHub and select **Actions**.
5. Select **Build Android APK** and press **Run workflow** (or wait for the automatic build after a push).
6. When the run finishes successfully, open it and download the **BillyTouch-debug-apk** artifact.
7. Extract the ZIP and install `app-debug.apk` on the Android phone. Android may ask you to allow installation from the browser or file manager you used.

The workflow uses Java 17, Android SDK 35 and Gradle 8.9. The generated debug APK is for testing, not a Play Store release.

## Build locally with Android Studio

Open this folder in Android Studio (Giraffe or newer), use JDK 17, allow Gradle sync, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**. Minimum Android version: 6.0 (API 23).

## Controls

Use ‹ and › to switch modes. Touch and drag inside the display to interact. The app runs full-screen in portrait and keeps the screen awake.
