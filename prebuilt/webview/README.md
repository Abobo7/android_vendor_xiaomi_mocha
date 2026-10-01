# Validated ARM WebView prebuilt

Package: `com.android.webview`, version `115.0.5781.0`, ABI `armeabi-v7a`.
This is the user-supplied APK selected on 2026-09-27 and used by the validated
mocha Android 9 builds and Android 10 r15. Its bytes are unchanged; SHA256SUMS
records the input APK, before the platform build signs it with its build key.

This file is separate from the original NVIDIA/Xiaomi proprietary blobs.
The device's `prepare-webview.sh` installs it into the existing platform
WebView module after repo sync. Do not apply Git LFS pointer text as an APK.

The APK's embedded notices and licenses are retained. This is a frozen
compatibility baseline, not a claim that Chromium 115 has current security fixes.
