# InstallGuard for Android
the trick is to forget the password after installation so you could not delete it or remove protection . only way reset the phone.

**An Android family-safety and device-restriction application.**

> **WARNING — DEVICE-OWNER APP:** This application can restrict device functions and, depending on its configuration, suspend or uninstall applications, hide preinstalled apps, apply Chrome policies and use a local VPN to block selected app traffic. Device Owner provisioning is a powerful Android management role. Read this document and back up the device before proceeding.

## Project status

- Version: **1.6**
- Application ID: `com.example.installguard`
- Language: Kotlin
- Android Gradle Plugin: 8.5.2
- Kotlin plugin: 1.9.24
- Compile SDK: 34
- Minimum SDK: 26 (Android 8.0)
- The supplied ZIP contains source code, but **does not contain a ready-to-install APK**.
- The supplied ZIP does not include the complete Gradle wrapper scripts and wrapper JAR; open the project in Android Studio and allow it to configure/sync Gradle.

This project has not been independently security-audited or certified.

## Features documented by version 1.6

- App-install monitoring and restrictions.
- Optional removal or suspension of selected browser, VPN, proxy, DNS-changer and torrent-related applications.
- App-name and package-name matching rules, with a keep/allow list for false positives.
- A local per-app VPN filter for selected blocked applications.
- Chrome filtering policies, including URL block lists and Safe Sites settings where supported.
- Family DNS configuration and SafeSearch-related settings.
- Password-protected release of protections.

Some features require Device Owner provisioning, a user-approved VPN permission, Chrome, or additional system permissions. Behaviour varies by Android version and device manufacturer.

## Download

When a tested APK is published, download it from the official repository's **Releases** page. The APK should be attached to a versioned release, with a SHA-256 checksum and release notes.

Do not install APKs from unofficial mirrors. Android may show an installation warning because the APK is distributed outside Google Play. Only proceed after verifying the source and checksum.

## Build the APK from source

### Requirements

- Android Studio with Android SDK Platform 34 installed
- JDK 17
- Internet access for Gradle to download required build dependencies
- Android SDK Build-Tools compatible with the installed Android Studio

### Steps using Android Studio

1. Extract the source ZIP.
2. Open Android Studio.
3. Choose **Open** and select the `InstallGuard` project folder (the folder containing `settings.gradle.kts`).
4. Allow Gradle sync to finish. Install any SDK components Android Studio requests.
5. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. For a debug build, Android Studio will show a notification when the APK is ready.
7. The usual output location is `app/build/outputs/apk/debug/app-debug.apk`.
8. Test on a spare device before using it on a child's or family member's primary phone.

### Create a signed release APK

1. In Android Studio choose **Build > Generate Signed Bundle / APK**.
2. Select **APK**.
3. Create or select a signing key (keystore).
4. Keep the keystore and passwords in a secure offline backup. Never commit them to GitHub.
5. Choose the release build variant and finish the wizard.
6. Test the resulting release APK on supported devices.
7. Publish the APK and its SHA-256 checksum as assets in a GitHub Release.

A debug APK is for testing. Use a properly signed release APK for public distribution, and protect the signing key carefully.

## Installation for ordinary testing

1. Download the APK from the official release.
2. On the Android device, allow installation from the file manager or browser used to open the APK.
3. Install and open InstallGuard.
4. Read each permission explanation and grant only permissions you understand.
5. Set the application password.
6. Test the features that do not require Device Owner provisioning.

Android's Device Owner role is separate from an ordinary app installation. Do not assume all protections are active merely because the APK installed successfully.

## Device Owner provisioning — advanced users only

**This procedure can require a freshly reset device and can affect device setup. Back up all important data first.** The original project instructions require removing accounts before provisioning. Do not proceed on a phone containing important data or accounts unless you understand the consequences.

For a controlled test device:

1. Back up the device and perform a factory reset if required by Android's provisioning rules.
2. Complete initial setup without adding personal accounts, following the requirements for your Android version and manufacturer.
3. Enable Developer options and USB debugging.
4. Connect the phone to a computer with Android Platform Tools (`adb`) installed.
5. Confirm that the device is detected:
   ```bash
   adb devices
   ```
6. Install the APK if it is not already installed:
   ```bash
   adb install path/to/InstallGuard.apk
   ```
7. Provision Device Owner using the package/component from this project:
   ```bash
   adb shell dpm set-device-owner com.example.installguard/.AdminReceiver
   ```
8. The project README also documents this optional permission grant for DNS-related functionality:
   ```bash
   adb shell pm grant com.example.installguard android.permission.WRITE_SECURE_SETTINGS
   ```
9. Open InstallGuard, set its password, review all settings and enable protections deliberately.
10. Test allowed apps, blocked apps, Play Store installs, Chrome access, VPN behaviour, reboot behaviour and the release procedure.

The `dpm set-device-owner` command can fail if the device is not eligible, has accounts or management already configured, or the manufacturer restricts provisioning. Do not repeatedly experiment on your everyday phone.

## Permissions and important behaviour

The manifest requests or declares permissions/features including:

- `QUERY_ALL_PACKAGES` — broad app visibility, used for app classification and restrictions.
- `RECEIVE_BOOT_COMPLETED` — restart relevant functionality after reboot.
- Foreground service permissions — support ongoing monitoring.
- `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` — request exemption so background monitoring is less likely to be stopped.
- `WRITE_SECURE_SETTINGS` — a protected permission that generally cannot be granted by an ordinary user in Settings; the project documents an ADB grant.
- Device Admin receiver and Device Owner provisioning — allow device-management policies.
- VPN service — filter traffic for selected apps after required approval/provisioning.
- Notifications — disclose ongoing foreground activity where Android requires it.

The app may suspend or uninstall apps that match its rules. Broad name-based matching can produce false positives. Review the matching-app preview and add legitimate apps to the keep list before enabling protection.

## Privacy and transparency

The app needs broad visibility of installed apps to classify them. It may apply device-wide policies and monitor app installation/update events. Its local VPN can inspect routing metadata needed to decide which selected apps should be blocked; do not describe this as a full-content inspection system unless that is independently verified.

Before public release, publish a privacy policy that accurately describes:
- what app/package information is read;
- what information is stored locally;
- whether any information leaves the device;
- what network destinations are contacted;
- how logs and settings are deleted;
- how users can release protections and uninstall the app.

Tell the device owner and the person using the device what the software does. Do not install it secretly or use it to monitor someone without their knowledge and appropriate authority.

## Release / uninstall

Use the in-app **Release all protections** workflow and enter the password before uninstalling. Test this workflow on every supported Android version and manufacturer before publishing. Device Owner status and certain policies may require additional documented steps; do not promise that uninstalling the APK alone reverses all management settings.

## Limitations

- Device Owner provisioning is not available in every device state or on every manufacturer build.
- Chrome policies only affect supported Chrome configurations.
- Preinstalled system apps may not be uninstallable; the app may only be able to hide or restrict them.
- App classification and name matching can be wrong.
- VPN filtering can be affected by Android VPN limits, battery management and other VPN applications.
- No parental-control tool can guarantee complete protection from harmful content or all bypass methods.

## Reporting security issues

Please do not publish passwords, personal device logs or exploitable vulnerability details in public issues. Use the private security-reporting method configured in the repository's **Security** tab.

## Open-source licence

A licence has not yet been selected. Until a licence file is added by the owner, do not assume that others may redistribute, modify or commercially reuse the code.

## Disclaimer

InstallGuard is provided "as is", without warranty. It can restrict device functionality, remove applications, block legitimate services or require device recovery if misconfigured. The device owner is responsible for backups, consent, setup, testing and safe use.
