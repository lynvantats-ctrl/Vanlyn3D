VANLYN3D ANDROID APP PROJECT

This is an Android Studio project that wraps the supplied Vanlyn3D standalone 3D modeling app in a native Android WebView shell.

Included:
- Vanlyn3D standalone HTML with its Three.js engine bundled inside (works offline for core modeling)
- Android launcher activity and app icon
- Local browser storage enabled for saved projects/settings
- Android document picker for opening JSON project files
- Android Downloads bridge for saving exported JSON projects
- Internet permission for optional online connectivity/features

HOW TO BUILD AN APK
1. Install Android Studio on a computer.
2. Extract this ZIP.
3. In Android Studio choose Open, then select the extracted Vanlyn3D-Android folder.
4. Allow Gradle sync and install the Android SDK Platform 35 if prompted.
5. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Android Studio will show the APK location (usually app/build/outputs/apk/debug/app-debug.apk).
7. Transfer the APK to your Android phone and install it. If prompted, allow installing apps from that source.

IMPORTANT
- This environment does not have the Android SDK or Gradle installed, so an APK could not be compiled or tested here. This ZIP is the Android Studio source project, not an installable APK yet.
- The 3D engine and main app are bundled locally, so core modeling can run without internet. Internet is only needed for any optional external/online features.
- WebGL support depends on the Android System WebView/Chrome version and device GPU. Keep Android System WebView updated.
