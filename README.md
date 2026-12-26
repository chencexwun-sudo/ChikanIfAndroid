# ChikanIfAndroid

This repository contains the build automation for the Android port of **痴漢の衝動if**.

## Build input required

The Android Studio project archive is not committed to this repository. Upload it to a GitHub Release:

1. Open **Releases** and create a release with tag `source`.
2. Attach the exact file `ChikanIfAndroid_Project.zip`.
3. Publish the release.
4. The **Build Android APK** workflow will start automatically.

The archive must contain the Android project, including `settings.gradle`, the `app/` module, and the game assets.

## Download the APK

When the workflow completes successfully, open **Actions**, select the completed **Build Android APK** run, and download the `ChikanIfAndroid-debug-apk` artifact.

This workflow creates a debug-signed APK for installation/testing. It does not produce a Play Store release signing key or a production release APK.
