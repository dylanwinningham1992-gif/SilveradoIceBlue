SILVERADO ICE BLUE — starter Android launcher source project
===========================================================

What is included
- Android WebView app shell (Kotlin)
- 1024x600-style responsive dashboard UI (HTML/CSS/JS)
- Separate rainy-night pickup hero image
- App launch hooks for Maps, YouTube, Music, Phone, Bluetooth/Settings and Torque

Important status
- This is SOURCE CODE, not a compiled APK.
- It has not been built or tested on the Eonon head unit.
- Readout numbers (408 HP, 455 lb-ft, temperatures and AFR) are DEMO placeholders,
  not live OBD2 data. The speed display is also a demo placeholder.
- App package names vary by radio. Missing apps will show a short message.
- Torque live data, radio tuner controls, navigation route data, and real speed
  integration still need to be connected and tested on the actual Eonon.

Next build step
Open this folder as an Android/Gradle project in a compatible Android IDE.
The project uses Android Gradle Plugin 8.6.1, Kotlin 2.0.20, compile SDK 35.
A compatible JDK and Android SDK/build tools are required. Gradle may need internet
access to download dependencies on the first build.

Project package: com.winningham.silverado
App label: Silverado Ice Blue
Minimum Android version: Android 6.0 (API 23)
