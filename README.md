# Pixel - Android App

A modern Android application built with Kotlin and Gradle.

## Prerequisites

- Android SDK 34 (API level 34)
- JDK 11 or higher
- Gradle 8.0 or higher

## Building the APK

### Debug APK
```bash
./gradlew assembleDebug
```
The debug APK will be generated at: `app/build/outputs/apk/debug/app-debug.apk`

### Release APK
```bash
./gradlew assembleRelease
```
The release APK will be generated at: `app/build/outputs/apk/release/app-release.apk`

## Automated Builds

This project uses **GitHub Actions** to automatically build APKs:
- Debug builds run on every push and pull request
- Release builds run on pushes to the main branch

Find the built APKs in the **Actions** tab under artifacts.

## Project Structure

```
Pixel/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── kotlin/com/pixeledgezz456/pixel/
│   │   │   ├── res/
│   │   │   └── AndroidManifest.xml
│   │   └── test/
│   ├── build.gradle
│   └── proguard-rules.pro
├── build.gradle
├── settings.gradle
└── gradle.properties
```

## Next Steps

1. **Push your source code** to replace the placeholder files
2. **Update `app/build.gradle`** with your project dependencies
3. **Customize `AndroidManifest.xml`** with your app permissions and activities
4. **Add your resources** (layouts, drawables, strings) to `app/src/main/res/`

## Building Locally

```bash
# Clone the repository
git clone https://github.com/pixeledgezz456-eng/Pixel.git
cd Pixel

# Build debug APK
./gradlew assembleDebug

# Build and install on connected device
./gradlew installDebug
```

## Release Signing

For release APKs, you need to configure signing. Create a keystore:

```bash
keytool -genkey -v -keystore release.keystore -keyalg RSA -keysize 2048 -validity 10000 -alias pixel
```

Then update `app/build.gradle` with your keystore details.

---

Built with ❤️ using Android Studio and Gradle
