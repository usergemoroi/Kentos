# GameBlaster Pro - Native Code Documentation

This document provides comprehensive documentation for the native C/C++ code in the GameBlaster Pro application.

## Overview

The GameBlaster Pro application uses two main native libraries:

1. **libBlackBox.so** - Core native functionality for security, file operations, and system utilities
2. **libclient.so** - Client-side native operations including ESP, overlay, cheats, and network operations

## Native Libraries

### 1. libBlackBox.so

**Purpose**: Core native functionality including security checks, file operations, encryption, and system utilities.

**Size**: 852 KB (ARM64-v8a)

**Main Components**:

- **Security Module**: APK signature verification, tampering detection, root detection, emulator detection, debugger detection
- **File Operations**: File existence checks, directory creation, file copying, file deletion
- **Encryption**: AES encryption/decryption, data hashing, base64 encoding/decoding
- **System Utilities**: Shell command execution, system property access, logging
- **Network Utilities**: Internet connection checking, local IP address retrieval

**Key Functions**:

- `VerifySignature()` - Verifies APK signature integrity
- `CheckTampering()` - Detects if the APK has been tampered with
- `IsRootedDevice()` - Checks if device is rooted
- `IsEmulator()` - Checks if running on emulator
- `IsDebuggerAttached()` - Checks if debugger is attached
- `EncryptData()` / `DecryptData()` - Encrypts and decrypts data
- `ExecuteShellCommand()` - Executes shell commands
- `GetDeviceFingerprint()` - Generates unique device fingerprint

**JNI Interfaces**:

The BlackBox library provides JNI interfaces to the Java class `kentos.loader.Component.DownloadZip`:

```java
public class DownloadZip {
    public static native boolean verifySignature(String apkPath);
    public static native boolean checkTampering();
    public static native String getDeviceFingerprint();
    public static native boolean validateLicense(String licenseKey);
    public static native boolean isRootedDevice();
    public static native boolean isEmulator();
    public static native boolean isDebuggerAttached();
    public static native boolean executeShellCommand(String command);
    public static native String executeShellCommandWithOutput(String command);
    public static native boolean fileExists(String path);
    public static native boolean createDirectory(String path);
    public static native boolean deleteFile(String path);
    public static native boolean copyFile(String src, String dest);
    public static native String encryptData(String data, String key);
    public static native String decryptData(String data, String key);
    public static native String generateAESKey();
    public static native boolean checkInternetConnection();
    public static native String getLocalIPAddress();
    public static native void logMessage(String tag, String message);
    public static native void logError(String tag, String message);
    public static native void setConfigValue(String key, String value);
    public static native String getConfigValue(String key, String defaultValue);
}
```

### 2. libclient.so

**Purpose**: Client-side operations including API server communication, ESP functionality, overlay management, and cheat features.

**Size**: 3.5 MB (ARM64-v8a)

**Main Components**:

- **API Server**: Communication with remote servers for configuration and updates
- **Network Module**: HTTP requests, file downloads, network status checking
- **ESP Module**: Entity rendering, visual enhancements, player highlighting
- **Overlay Module**: On-screen display management, UI rendering
- **Cheat Module**: Aimbot, bullet modifications, game enhancements

**Key Functions**:

- `CheckServer()` - Checks server status
- `EXP()` - Gets experience points
- `Pw()` - Gets password/token
- `URLJSON()` - Gets configuration URL
- `InitializeESP()` / `ShutdownESP()` - ESP system management
- `SetESPEnabled()` / `IsESPEnabled()` - ESP toggle
- `InitializeAimbot()` / `ShutdownAimbot()` - Aimbot system management
- `SetAimbotEnabled()` / `IsAimbotEnabled()` - Aimbot toggle
- `InitializeBullet()` / `ShutdownBullet()` - Bullet modification system management
- `SetBulletEnabled()` / `IsBulletEnabled()` - Bullet modification toggle

**JNI Interfaces**:

The client library provides JNI interfaces to multiple Java classes:

#### ApiServer.java
```java
public class ApiServer {
    public static native String CheckServer();
    public static native String EXP();
    public static native String Pw();
    public static native String URLJSON();
    public static native String activity();
    public static native String checkSuspiciousAppsNative();
    public static native String fdjhvf();
    public static native String getGrup();
    public static native String getOwner();
    public static native String getTelegram();
    public static native String mainURL();
    public static native String sockallversion();
    public static native String sockindia();
}
```

#### ToggleAim.java
```java
public class ToggleAim {
    public native void ToggleAim(boolean enabled);
}
```

#### ToggleBullet.java
```java
public class ToggleBullet {
    public native void ToggleBullet(boolean enabled);
}
```

## Native Code Structure

The native code is organized in the following directory structure:

```
app/src/main/cpp/
├── CMakeLists.txt                  # Main CMake configuration
├── include/                        # Header files
│   ├── blackbox/                  # BlackBox headers
│   │   ├── blackbox.hpp           # Main BlackBox header
│   │   ├── types.hpp              # Type definitions
│   │   ├── utils.hpp              # Utility functions
│   │   └── ...
│   └── client/                    # Client headers
│       ├── client.hpp             # Main client header
│       ├── network.hpp            # Network functionality
│       └── ...
├── src/                           # Source files
│   ├── blackbox/                  # BlackBox implementation
│   │   ├── blackbox.cpp           # Main implementation
│   │   ├── impl_core.cpp          # Core utilities
│   │   ├── impl_security.cpp      # Security functions
│   │   └── impl_utils.cpp         # Utility implementations
│   └── client/                    # Client implementation
│       ├── client.cpp             # Main client implementation
│       ├── network.cpp            # Network implementation
│       ├── api_server.cpp         # API server JNI
│       └── security.cpp           # Security functions
├── jni/                           # JNI interface
│   ├── jni_interface.cpp          # JNI bindings
│   └── jni_interface.hpp          # JNI header
└── android/                        # Android-specific modules
    ├── esp/                       # ESP functionality
    │   ├── esp.hpp                 # ESP header
    │   └── esp.cpp                 # ESP implementation
    ├── overlay/                   # Overlay functionality
    │   ├── overlay.hpp             # Overlay header
    │   └── overlay.cpp             # Overlay implementation
    └── cheat/                     # Cheat functionality
        ├── cheat.hpp              # Cheat header
        ├── cheat.cpp              # Cheat implementation
        ├── aimbot.cpp             # Aimbot implementation
        └── bullet.cpp             # Bullet modification
```

## Build Configuration

The native code is built using CMake with the following configuration:

### Main CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.18.1)

project("GameBlasterProNative")

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

include_directories(
    ${CMAKE_SOURCE_DIR}/include
    ${CMAKE_SOURCE_DIR}/include/blackbox
    ${CMAKE_SOURCE_DIR}/include/client
    ${CMAKE_SOURCE_DIR}/jni
)

add_subdirectory(src/blackbox)
add_subdirectory(src/client)

set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/libs/${ANDROID_ABI})
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
```

### BlackBox CMakeLists.txt

```cmake
add_library(BlackBox SHARED
    src/blackbox/blackbox.cpp
    src/blackbox/impl_core.cpp
    src/blackbox/impl_security.cpp
    src/blackbox/impl_utils.cpp
    jni/jni_interface.cpp
)

target_link_libraries(BlackBox
    log
    android
    ${JNI_LIBRARIES}
)
```

### Client CMakeLists.txt

```cmake
add_library(client SHARED
    src/client/client.cpp
    src/client/network.cpp
    src/client/api_server.cpp
    src/client/security.cpp
    android/esp/esp.cpp
    android/overlay/overlay.cpp
    android/cheat/cheat.cpp
    android/cheat/aimbot.cpp
    android/cheat/bullet.cpp
    jni/jni_interface.cpp
)

target_link_libraries(client
    log
    android
    ${JNI_LIBRARIES}
)
```

## Key Features

### 1. ESP (Extra Sensory Perception)

The ESP module provides visual enhancements for gameplay:

- **Entity Rendering**: Highlights players and objects
- **Box Types**: 2D, 3D, and corner boxes
- **Color Customization**: RGB color selection with alpha
- **Distance Filtering**: Only show entities within specified range
- **Information Display**: Names, health, distance

### 2. Overlay System

The overlay system provides on-screen UI elements:

- **Position Control**: X, Y coordinates
- **Size Control**: Width, height
- **Visibility Toggle**: Show/hide overlay
- **Click-Through Mode**: Allow touch events to pass through
- **Draggable**: Move overlay with touch
- **Opacity Control**: Adjust transparency
- **Drawing Functions**: Text, rectangles, lines

### 3. Aimbot

The aimbot module provides targeting assistance:

- **Target Selection**: Automatic enemy targeting
- **Sensitivity Control**: Adjust aiming speed
- **Smoothness Control**: Adjust aiming smoothness
- **FOV Control**: Field of view for target detection
- **Bone Selection**: Target specific body parts
- **Auto Shoot**: Automatic firing
- **Visibility Check**: Only target visible enemies
- **Team Check**: Avoid targeting teammates

### 4. Bullet Modifications

The bullet module provides weapon enhancements:

- **Speed Control**: Adjust bullet speed
- **Damage Control**: Adjust bullet damage
- **No Recoil**: Eliminate weapon recoil
- **No Spread**: Eliminate bullet spread
- **Infinite Ammo**: Unlimited ammunition

## Security Features

The BlackBox library implements comprehensive security measures:

1. **APK Signature Verification**: Ensures the APK hasn't been modified
2. **Tampering Detection**: Detects code modifications
3. **Root Detection**: Identifies rooted devices
4. **Emulator Detection**: Detects emulator environments
5. **Debugger Detection**: Identifies attached debuggers
6. **Device Fingerprinting**: Generates unique device identifiers
7. **License Validation**: Verifies user licenses
8. **Data Encryption**: Protects sensitive data

## Network Features

The client library includes network functionality:

1. **HTTP Requests**: GET, POST, PUT, DELETE
2. **File Downloads**: Download files from URLs
3. **Internet Checking**: Verify network connectivity
4. **URL Encoding/Decoding**: Handle URL parameters
5. **Base64 Encoding/Decoding**: Data encoding

## Thread Safety

All native modules implement thread safety:

- **Mutex Locking**: Prevents race conditions
- **Thread-Safe Operations**: Safe concurrent access
- **Atomic Operations**: For critical sections

## Error Handling

Comprehensive error handling is implemented:

- **Result Codes**: Standardized error codes
- **Exception Handling**: JNI exception management
- **Logging**: Detailed error logging
- **Validation**: Input parameter validation

## Performance Optimization

The native code is optimized for performance:

- **C++17 Standard**: Modern C++ features
- **Optimization Flags**: -O3, -funroll-loops
- **Inlining**: Critical functions inlined
- **Memory Management**: Efficient memory usage
- **Caching**: Frequent operations cached

## Building the Native Code

To build the native libraries:

1. Ensure Android NDK is installed
2. Open the project in Android Studio
3. Gradle will automatically build the native libraries
4. Built libraries will be placed in: `app/build/intermediates/cmake/`

## JNI Interface

The JNI interface provides seamless integration between Java and C++:

- **JNI_OnLoad**: Called when library is loaded
- **JNI_OnUnload**: Called when library is unloaded
- **JavaVM Reference**: Global JavaVM reference
- **JNIEnv Access**: Thread-safe JNI environment access
- **Exception Handling**: Proper exception management

## Usage Examples

### Java Usage

```java
// Load native libraries
System.loadLibrary("BlackBox");
System.loadLibrary("client");

// Call native methods
boolean isRooted = DownloadZip.isRootedDevice();
String fingerprint = DownloadZip.getDeviceFingerprint();
String serverStatus = ApiServer.CheckServer();

// Toggle cheats
ToggleAim aimService = new ToggleAim();
aimService.ToggleAim(true);

ToggleBullet bulletService = new ToggleBullet();
bulletService.ToggleBullet(true);
```

### C++ Usage

```cpp
// Initialize modules
BlackBox::Initialize();
Client::Initialize();
ESP::Initialize();
Overlay::Initialize();
Cheat::Initialize();

// Use BlackBox functions
bool isRooted = BlackBox::IsRootedDevice();
std::string fingerprint = BlackBox::GetDeviceFingerprint();

// Use Client functions
std::string serverStatus = Client::CheckServer();
Client::SetAimbotEnabled(true);
Client::SetBulletEnabled(true);

// Use ESP functions
ESP::SetESPEnabled(true);
ESP::SetColor(1.0f, 0.0f, 0.0f, 1.0f);
ESP::SetMaxDistance(100.0f);

// Use Overlay functions
Overlay::SetVisible(true);
Overlay::SetPosition(100.0f, 100.0f);
Overlay::SetSize(300.0f, 200.0f);
Overlay::DrawText("Hello World", 50.0f, 50.0f, 12.0f, 1.0f, 1.0f, 1.0f, 1.0f);
```

## Documentation

For more detailed information:

- **Header Files**: See `app/src/main/cpp/include/` for complete API documentation
- **Source Files**: See `app/src/main/cpp/src/` for implementation details
- **JNI Bindings**: See `app/src/main/cpp/jni/` for Java-C++ integration

## Notes

1. The native code is designed for ARM64-v8a architecture
2. All native methods are thread-safe
3. Error handling is comprehensive
4. Logging is extensive for debugging
5. The code follows modern C++ best practices
6. Memory management is careful and efficient

## License

This native code is part of the GameBlaster Pro application and is subject to the same licensing terms as the main application.
