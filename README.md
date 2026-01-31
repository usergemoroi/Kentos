# GameBlaster Pro - Decompiled Android Project

This is a complete decompiled Android project from the APK file "GameBlaster Pro_5.4.apk".

## Project Information

- **Package Name**: kentos.loader
- **Version**: 5.4 (Version Code: 31)
- **Min SDK**: 24 (Android 7.0)
- **Target SDK**: 28 (Android 9.0)
- **Compile SDK**: 34 (Android 14.0)

## Project Structure

```
GameBlasterPro/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/              # Decompiled Java source code (from JADX)
│   │       │   ├── android/       # Android framework classes
│   │       │   ├── androidx/      # AndroidX support library classes
│   │       │   ├── black/         # Main application classes
│   │       │   ├── com/           # Third-party library classes
│   │       │   ├── kentos/        # Main application package
│   │       │   ├── kotlin/        # Kotlin standard library
│   │       │   ├── kotlinx/       # Kotlin extensions
│   │       │   ├── okhttp3/       # OkHttp networking library
│   │       │   ├── okio/          # Okio I/O library
│   │       │   └── org/           # Various libraries
│   │       │
│   │       ├── smali/             # Smali bytecode (complete bytecode representation)
│   │       │   ├── classes/       # classes.dex content
│   │       │   ├── smali_classes2/# classes2.dex content
│   │       │   └── smali_classes3/# classes3.dex content
│   │       │
│   │       ├── res/               # All application resources
│   │       │   ├── layout/        # XML layouts
│   │       │   ├── drawable/      # Images and graphics
│   │       │   ├── values/        # Strings, colors, dimensions, styles
│   │       │   ├── menu/          # Menu definitions
│   │       │   ├── anim/          # Animations
│   │       │   └── ...            # Other resource directories
│   │       │
│   │       ├── assets/            # Application assets
│   │       │   ├── empty.jar      # JAR file
│   │       │   └── junit.jar      # JUnit library
│   │       │
│   │       ├── jniLibs/           # Native libraries
│   │       │   └── arm64-v8a/     # ARM64 native libraries
│   │       │       ├── libBlackBox.so
│   │       │       └── libclient.so
│   │       │
│   │       ├── kotlin/            # Kotlin metadata and resources
│   │       │
│   │       └── AndroidManifest.xml # Application manifest
│   │
│   ├── build.gradle               # App-level build configuration
│   └── proguard-rules.pro         # ProGuard rules
│
├── build.gradle                   # Project-level build configuration
├── settings.gradle                # Project settings
├── gradle.properties              # Gradle properties
├── .gitignore                     # Git ignore file
└── README.md                      # This file
```

## Decompilation Details

### Tools Used

1. **JADX v1.4.7** - For decompiling DEX to Java source code
   - Decompiled 3,129 classes from 3 DEX files
   - Applied deobfuscation
   - Included bad code recovery for problematic classes

2. **APKTool v2.7.0** - For extracting resources and bytecode
   - Extracted all resources (layouts, drawables, values, etc.)
   - Extracted smali bytecode
   - Extracted native libraries
   - Extracted assets

### Components Included

- ✅ **Complete Java Source Code** (69 MB)
  - All classes from classes.dex, classes2.dex, classes3.dex
  - Main application code
  - Third-party libraries (AndroidX, Kotlin, OkHttp, etc.)
  - All inner and anonymous classes

- ✅ **Complete Smali Bytecode** (Included in project)
  - Original bytecode representation
  - Useful for understanding obfuscated code
  - Can be used for reference or patching

- ✅ **All Resources** (Comprehensive)
  - XML layouts
  - Drawable resources (images, vectors)
  - Values (strings, colors, dimensions, styles)
  - Menus and animations
  - Multiple language and configuration variants

- ✅ **Native Libraries**
  - libBlackBox.so (ARM64)
  - libclient.so (ARM64)

- ✅ **Assets**
  - empty.jar
  - junit.jar

- ✅ **Kotlin Metadata**
  - Kotlin standard library components
  - Coroutines support

## Building the Project

### Prerequisites

- Android Studio Arctic Fox or later
- JDK 8 or later
- Android SDK with API Level 34
- Gradle 8.1.4 or compatible

### Steps to Build

1. **Open in Android Studio**
   ```bash
   cd GameBlasterPro
   # Open this directory in Android Studio
   ```

2. **Sync Gradle**
   - Android Studio will automatically prompt to sync Gradle
   - Wait for dependencies to download

3. **Build the Project**
   ```bash
   # Using Gradle wrapper
   ./gradlew clean build
   
   # For release build
   ./gradlew assembleRelease
   
   # For debug build
   ./gradlew assembleDebug
   ```

4. **Install on Device**
   ```bash
   # Install debug build
   ./gradlew installDebug
   
   # Or use ADB directly
   adb install app/build/outputs/apk/debug/app-debug.apk
   ```

### Build Output Location

- Debug APK: `app/build/outputs/apk/debug/app-debug.apk`
- Release APK: `app/build/outputs/apk/release/app-release.apk`

## Dependencies

The project uses the following major libraries:

- **AndroidX Libraries**: Core, AppCompat, Material Design, RecyclerView, etc.
- **Kotlin**: v1.9.20 with Coroutines support
- **OkHttp**: v4.12.0 for networking
- **Okio**: v3.6.0 for efficient I/O
- **JUnit**: For testing

See `app/build.gradle` for complete dependency list.

## Known Issues & Limitations

1. **Compilation Warnings**: Decompiled code may have some compilation warnings due to:
   - Type inference issues
   - Generic type erasure
   - Obfuscated code patterns

2. **Native Libraries**: Only ARM64 architecture is included
   - Original APK only contained arm64-v8a libraries
   - App will only run on ARM64 devices

3. **Code Quality**: Decompiled code is not as clean as original source:
   - Some variable names are auto-generated (e.g., p000a, p007b)
   - Some methods may be harder to understand
   - Comments from original source are lost

4. **Signing**: The rebuilt APK will have a different signature
   - Cannot update over the original app
   - Some features relying on signature verification may not work

## File Sizes

Total project size breakdown:

- **Java Source Code**: ~69 MB
- **Smali Bytecode**: ~48 MB  
- **Resources**: ~15 MB
- **Native Libraries**: ~2 MB
- **Assets**: ~90 KB
- **Other Files**: ~1 MB

**Total**: ~135 MB (uncompressed source project)

## Security & Legal Notice

⚠️ **Important**: This is decompiled code from an APK file.

- Only use for educational, research, or personal backup purposes
- Respect intellectual property rights
- Do not redistribute or commercialize
- The original developers retain all rights to the application
- Reverse engineering may be prohibited in some jurisdictions

## Additional Information

### Permissions Used

The app requests numerous Android permissions including:
- SYSTEM_ALERT_WINDOW
- READ/WRITE_EXTERNAL_STORAGE
- INTERNET
- ACCESS_NETWORK_STATE
- And many more (see AndroidManifest.xml)

### Main Application Components

Based on the package structure:
- Main package: `kentos.loader`
- Core functionality: `black.*` package
- Additional components: `top.*` package

### Native Code

The app includes two native libraries:
- `libBlackBox.so` - Core native functionality
- `libclient.so` - Client-side native operations

## Building Tips

1. **First Build**: May take 10-15 minutes as Gradle downloads dependencies
2. **Clean Build**: Use `./gradlew clean` before building if you encounter issues
3. **Memory**: Increase Gradle heap size in `gradle.properties` if needed
4. **Offline Mode**: After first build, can use `./gradlew --offline build`

## Troubleshooting

### Build Errors

If you encounter build errors:

1. **Sync Gradle**: File → Sync Project with Gradle Files
2. **Clean Project**: Build → Clean Project
3. **Invalidate Caches**: File → Invalidate Caches / Restart
4. **Update Dependencies**: Check for newer versions in build.gradle
5. **Check SDK**: Ensure Android SDK 34 is installed

### Runtime Issues

- App may crash if signature verification is present
- Some network features may not work without proper API keys
- Device compatibility depends on ARM64 support

## Contact & Support

This is a decompiled project for analysis purposes. For the original app:
- Original APK: GameBlaster Pro_5.4.apk
- Original Package: kentos.loader
- Original Version: 5.4

---

**Generated**: January 31, 2026  
**Decompilation Tools**: JADX v1.4.7, APKTool v2.7.0  
**Project Type**: Decompiled Android Application
