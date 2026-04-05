# 📱 Fix-It APK Installation Guide

This guide provides step-by-step instructions on how to install and run the **Fix-it** mobile application on your Android device using the standalone APK file.

---

## 🚀 Quick Download

| Build Type | Download Link | Environment |
|------------|---------------|-------------|
| **Production** | [Download FixIt-v1.0.apk](#) | `api.specialnest.in` |

> [!NOTE]
> The application is currently configured to point to the **Production Server** (`https://api.specialnest.in`). Ensure you have an active internet connection.

---

## 🛠️ Prerequisites

*   **Android OS**: Version 7.0 (Nougat) or higher.
*   **Storage**: At least 100MB of free space.
*   **Permissions**: The app requires Location, Camera (for profile pictures), and Microphone (for voice instructions).

---

## 📥 Installation Steps

### Step 1: Download the APK
Click on the download link above or go to the **Releases** section of this GitHub repository and download the latest `.apk` file to your mobile device.

### Step 2: Enable "Unknown Sources"
Since this app is not being installed from the Google Play Store, you may need to allow your browser or file manager to install unknown apps:
1.  Open your device **Settings**.
2.  Go to **Apps & notifications** > **Advanced** > **Special app access**.
3.  Select **Install unknown apps**.
4.  Choose the app you used to download the APK (e.g., Chrome or Files) and toggle on **Allow from this source**.

### Step 3: Install the App
1.  Locate the downloaded `.apk` file in your **Downloads** folder.
2.  Tap on the file.
3.  A prompt will appear asking if you want to install the application. Tap **Install**.
4.  If prompted by **Play Protect**, tap **Install Anyway** (this is common for debug/ad-hoc builds).

### Step 4: Launch and Login
1.  Open the **Fix-it** app from your app drawer.
2.  Select your role (**Customer** or **Service Provider**).
3.  Follow the OTP or Password login process to start using the platform.

---

## ⚠️ Troubleshooting

*   **App Not Installed**: This usually happens if there is an existing version of the app with a different signature. Uninstall the previous version and try again.
*   **Connection Error**: Ensure you are not behind a restrictive firewall that blocks `https://api.specialnest.in`.
*   **Location Issues**: Ensure "High Accuracy" location is enabled in your system settings for real-time tracking to work.

---

## 📁 For Developers: Building your own APK

If you wish to build the APK yourself from the source:

1.  Navigate to the `Fix-it` directory.
2.  Run the following command:
    ```bash
    flutter build apk --release
    ```
3.  The generated APK will be located at:
    `build/app/outputs/flutter-apk/app-release.apk`

---
*Built with ❤️ by the DigiS Team*
