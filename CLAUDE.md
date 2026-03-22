# CLAUDE.md — SwarmWings

## Project Overview

SwarmWings is an Android application for Wi-Fi Direct (Wi-Fi P2P) peer-to-peer communication, designed with swarm robotics potential. Devices auto-discover and connect to peers with "aiwings" in their device name, then communicate via UDP broadcast messages.

**Language:** Kotlin (primary), C++ (NDK/JNI)
**Platform:** Android (minSdk=24 / Android 7.0, targetSdk=33, compileSdk=34)
**Build System:** Gradle with Kotlin DSL (`build.gradle.kts`)

---

## Repository Structure

```
SwarmWings/
├── AndroidNDKApp/              # Main Android Studio project
│   ├── app/
│   │   ├── src/
│   │   │   ├── main/
│   │   │   │   ├── java/com/example/androidndkapp/
│   │   │   │   │   ├── MainActivity.kt           # Entry point, Wi-Fi P2P + UDP orchestration
│   │   │   │   │   ├── WifiDirectBroadcastReceiver.kt  # Handles P2P state-change broadcasts
│   │   │   │   │   ├── DeviceListListener.kt     # Peer discovery & auto-connect logic
│   │   │   │   │   └── UdpSocket.kt              # UDP send/receive on port 8080
│   │   │   │   ├── cpp/                          # Android NDK C++ code
│   │   │   │   │   ├── jni-facade.cpp            # JNI bridge
│   │   │   │   │   ├── native-lib.cpp
│   │   │   │   │   ├── fibonacci/
│   │   │   │   │   │   ├── fibonacci.cpp         # Recursive Fibonacci implementation
│   │   │   │   │   │   └── fibonacci.h
│   │   │   │   │   └── CMakeLists.txt            # CMake 3.22.1 native build config
│   │   │   │   ├── res/                          # Android resources (layouts, menus, values)
│   │   │   │   └── AndroidManifest.xml           # Permissions and app metadata
│   │   │   ├── test/                             # JUnit4 unit tests
│   │   │   └── androidTest/                      # Espresso instrumented tests
│   │   ├── build.gradle.kts                      # App module dependencies and build config
│   │   └── proguard-rules.pro
│   ├── build.gradle.kts                          # Root Gradle config (plugins)
│   ├── settings.gradle.kts                       # Project structure and repositories
│   ├── gradle.properties                         # JVM args, AndroidX flags, Kotlin style
│   └── gradlew / gradlew.bat                     # Gradle wrapper executables
├── wireshark_logs/                               # 802.11 packet captures (.pcapng)
│   ├── 01-discoverPeers*.pcapng                  # Peer discovery captures (channels 1, 6, 11)
│   └── 02-inviteConfirm*.pcapng                  # Connection negotiation captures
└── README.md                                     # Project documentation and research notes
```

---

## Key Source Files

### `MainActivity.kt`
- Application entry point; manages the full lifecycle of Wi-Fi Direct and UDP.
- Initializes `WifiP2pManager` and `Channel`.
- Registers/unregisters `WifiDirectBroadcastReceiver` on resume/pause.
- Runs a **2-minute coroutine timer** to call `discoverPeers()` repeatedly.
- Sends and receives UDP messages via `UdpSocket`.
- Declares external JNI function: `computeFibonacciNative(n: Int): String`

### `WifiDirectBroadcastReceiver.kt`
- `BroadcastReceiver` for these P2P intents:
  - `WIFI_P2P_STATE_CHANGED_ACTION` — Wi-Fi enabled/disabled
  - `WIFI_P2P_PEERS_CHANGED_ACTION` — peer list updated
  - `WIFI_P2P_CONNECTION_CHANGED_ACTION` — connection state change
  - `WIFI_P2P_THIS_DEVICE_CHANGED_ACTION` — local device info change

### `DeviceListListener.kt`
- Implements `WifiP2pManager.PeerListListener`.
- Filters discovered peers for those with **"aiwings"** in the device name.
- Auto-connects to `AVAILABLE` peers using **PBC (Push Button Config)**.
- On connection, retrieves `WifiP2pInfo` and group info; updates UI.

### `UdpSocket.kt`
- Listens and sends on **UDP port 8080**.
- Thread pool size: `CPU_COUNT * 5` threads for concurrent receive.
- **Sends each message 5 times** to compensate for UDP packet loss.
- Uses Android `Handler` to post received messages back to the UI thread.

### C++ / NDK
- `jni-facade.cpp`: JNI bridge exposing `computeFibonacciNative` to Kotlin.
- `fibonacci/fibonacci.cpp`: Recursive Fibonacci (demo of NDK integration).
- Compiled into shared library `libandroidndkapp.so`.

---

## Build System

### Prerequisites
- Android Studio (Hedgehog or later recommended)
- Android NDK (required for C++ compilation)
- CMake 3.22.1+
- JDK 8+ (Java 1.8 source/target compatibility)

### Gradle Properties
```properties
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
android.nonTransitiveRClass=true
```

### Common Gradle Commands
```bash
cd AndroidNDKApp

# Build debug APK
./gradlew assembleDebug

# Build release APK
./gradlew assembleRelease

# Run unit tests
./gradlew test

# Run instrumented tests (requires connected device/emulator)
./gradlew connectedAndroidTest

# Full build
./gradlew build

# Clean build
./gradlew clean
```

---

## Android Permissions

Declared in `AndroidManifest.xml`:
- `ACCESS_WIFI_STATE` / `CHANGE_WIFI_STATE`
- `ACCESS_NETWORK_STATE` / `CHANGE_NETWORK_STATE`
- `INTERNET`
- `ACCESS_FINE_LOCATION` (required for Wi-Fi Direct peer discovery on API < 33)
- `NEARBY_WIFI_DEVICES` (required for Wi-Fi Direct on API 33+, Android 13+)

The code conditionally requests `NEARBY_WIFI_DEVICES` vs `ACCESS_FINE_LOCATION` based on SDK version (checks `Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU`).

---

## Architecture and Conventions

### Code Style
- **Naming:** PascalCase for classes, camelCase for variables/functions, SCREAMING_SNAKE_CASE for constants.
- **Package:** `com.example.androidndkapp`
- **Kotlin code style:** `official` (set in `gradle.properties`)

### Architecture Pattern
- Activity-based UI (single `MainActivity`).
- BroadcastReceiver for async Wi-Fi events (`WifiDirectBroadcastReceiver`).
- Callback listeners for P2P operations (`DeviceListListener`).
- Kotlin coroutines for periodic peer discovery (2-min interval).
- `Handler` for marshalling results back to the UI thread.

### Wi-Fi Direct Device Naming
- Device name is set via **reflection** on undocumented Android APIs (behavior differs by SDK version).
- The "aiwings" naming convention is how swarm nodes identify each other in peer discovery.

### UDP Messaging
- All inter-device messaging uses UDP broadcast on **port 8080**.
- Messages are sent 5× for reliability (fire-and-forget, no ACK).

### Testing
- Both `test/` and `androidTest/` directories contain only boilerplate examples.
- No project-specific tests exist yet — adding meaningful tests is a TODO.

---

## Key Technical Decisions

| Decision | Rationale |
|----------|-----------|
| Wi-Fi Direct (P2P) | Infrastructure-free, device-to-device networking |
| UDP over TCP | Lower latency, tolerates packet loss with redundant sends |
| "aiwings" name filter | Identifies swarm members among all discovered peers |
| NDK/JNI Fibonacci | Demonstrates native compute integration (placeholder for future DSP/algo work) |
| Coroutine-based discovery | Non-blocking periodic peer discovery without blocking the UI thread |
| PBC (Push Button Config) | Automated connection without user interaction |
| Reflection for device name | No public Android API available; reflection accesses internal method |

---

## Wi-Fi 802.11 Analysis

The `wireshark_logs/` directory contains real packet captures from device testing:
- `01-discoverPeers*.pcapng`: Captures on channels 1, 6, 11 (Wi-Fi social channels used for P2P probing)
- `02-inviteConfirm*.pcapng`: Connection invitation and confirmation frames

These are useful for debugging P2P discovery and connection negotiation issues.

### Monitoring Tools (Linux)
```bash
# Enable monitor mode
sudo airmon-ng start wlan0

# Capture on Wi-Fi channel 1
sudo iwconfig wlan0mon channel 1
sudo wireshark -i wlan0mon

# Alternative
sudo tcpdump -i wlan0mon -w capture.pcap
```

> **Note:** Android SDK 34 uses randomized MAC addresses for Wi-Fi P2P, which affects device tracking in packet captures.

---

## Known Issues and TODOs

From the README:
- [ ] Hardware selection for swarm nodes (Raspberry Pi vs. dedicated Android devices)
- [ ] Android OS options exploration (AOSP, LineageOS)
- [ ] Distance measurement: RSSI-based, UWB, camera-based approaches
- [ ] Swarm algorithm integration (consensus, flocking, task allocation)
- [ ] Replace boilerplate tests with meaningful unit and integration tests
- [ ] Replace `com.example.androidndkapp` package name with a project-specific identifier
- [ ] Evaluate replacing recursive Fibonacci NDK demo with real compute workload

---

## Development Workflow

1. Open `AndroidNDKApp/` in Android Studio.
2. Connect an Android device (API 24+) with USB debugging enabled.
3. Use `./gradlew assembleDebug` or the Run button in Android Studio to build and deploy.
4. For Wi-Fi Direct testing, two physical devices are required (emulators do not support Wi-Fi P2P).
5. Ensure both test devices have "aiwings" in their Wi-Fi Direct device name (set in the app or via system settings reflection).

## Git Conventions

- Main branch: `master`
- Feature/AI branches: `claude/<description>-<id>`
- Commit messages are short and descriptive (imperative mood preferred).
