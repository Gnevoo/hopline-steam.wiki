# For Developers

Hopline Steam is a standalone Kotlin/Gradle project (`dev.hopline:hopline-steam`) that builds against Hopline's public transport API v1 (`dev.hopline.api.transport`) without depending on any Minecraft classes.

## Architecture overview

- **No Minecraft classes:** The add-on compiles only against `dev.hopline.api.transport` (`HoplineTransports`, `HoplineTransport`, `HostedRoute`, `RouteTunnel`, `TransportStatus`, `Text`, `SlowRelayContext`, `RouteAdvice`, `HoplineVoice`, `VoiceEndpoint`), JNA `5.12.1`, SLF4J `2.0.9`, and minimal Fabric/NeoForge loader interfaces.
- **One jar per loader:** Because it touches no version-specific Minecraft code, `build.gradle.kts` compiles one JVM 17 source set and packages two jars with loader-specific metadata and entrypoints:
  - `build/libs/hopline-steam-<version>-fabric.jar` (includes `fabric.mod.json` and `dev.hopline.steam.fabric.HoplineSteamFabric`, excludes NeoForge files)
  - `build/libs/hopline-steam-<version>-neoforge.jar` (includes `META-INF/neoforge.mods.toml` and `dev.hopline.steam.neoforge.HoplineSteamNeoForge`, excludes Fabric files)
- **Runtime-provided dependencies:** `kotlin-stdlib`, Hopline, `jna`, `jna-platform`, `slf4j-api`, and loader APIs are all `compileOnly`. Minecraft provides JNA and SLF4J, Fabric Language Kotlin / Kotlin for Forge provides Kotlin, and Hopline is a required mod dependency.

## Building from source

### Prerequisites

- **JDK 17 or newer** (the build targets `JVM_17` and sets `java.disableAutoTargetJvm()` so it can compile against Hopline's Java 21 jar).
- **Hopline 1.1.0** (`dev.hopline:hopline-fabric-1.21.1:<hopline.version>`, configured in `gradle.properties`) published to either:
  - a local file Maven repository (default `../hopline/build/repo`, created by running `./gradlew publish` in a Hopline checkout), or
  - Maven Local (`./gradlew publishToMavenLocal` in a Hopline checkout).

### Build commands

Build both loader jars (using the default `../hopline/build/repo` or Maven Local):

```sh
./gradlew build
```

Point at a specific Hopline Maven repository path or URL:

```sh
./gradlew build -Phopline.repo=<path-or-url>
```

Override the Hopline version if needed:

```sh
./gradlew build -Phopline.version=<version>
```

Outputs are written to:

- `build/libs/hopline-steam-<version>-fabric.jar`
- `build/libs/hopline-steam-<version>-neoforge.jar`
- `build/libs/hopline-steam-<version>-forge.jar`

## JNA `steamclient` layer (`dev.hopline.steam.jna`)

Hopline Steam ships **no Steamworks SDK binaries** and **no `steam_api` library**. Instead, it talks directly to the player's installed Steam client library through JNA:

| File | Responsibility |
|---|---|
| `SteamLocator.kt` | Locates `steamclient64.dll` (Windows registry `ActiveProcess\SteamClientDll64`, `SteamPath`, or `C:\Program Files (x86)\Steam\steamclient64.dll`), `steamclient.so` (Linux `~/.steam/sdk64`, `~/.steam/steam/linux64`, `~/.local/share/Steam/linux64`, Flatpak path), or `steamclient.dylib` (macOS `~/Library/Application Support/Steam/...`). Checks whether Steam is running (`ActiveProcess\pid` on Windows, `~/.steam/steam.pid` on Linux). Writes `SteamAppId=480` and `SteamGameId=480` to the native process environment (`SetEnvironmentVariableW` / libc `setenv`) before loading the library, manages Windows `SetDllDirectoryW` so `steamclient64.dll` finds `tier0_s64.dll` and `vstdlib_s64.dll`, and toggles Windows' 1 ms timer (`timeBeginPeriod(1)`). |
| `SteamAbi.kt` | Pins every Steam interface version string (`SteamClient023`..`020`, `SteamUser023`, `SteamFriends017`, `SteamNetworkingSockets012`, `SteamNetworkingUtils004`), vtable index, struct size/offset, send flag, `EResult`, config key, and callback ID (`1221`). |
| `NativeInterface.kt` | Dispatches C++ virtual methods through a pointer's vtable (`this` as first argument; x64 only) and masks C++ `bool` return values to the low byte (`and 0xFF`). Avoids struct-returning C++ methods that differ across ABIs. |
| `SteamStructs.kt` | Reads and writes `SteamNetworkingIdentity`, `SteamNetConnectionInfo_t`, `SteamNetConnectionRealTimeStatus_t`, and `SteamNetworkingMessage_t` (including invoking `m_pfnRelease`). |
| `SteamClient.kt` | Loads the library once per process (requiring `Native.POINTER_SIZE == 8`), opens the pipe (`CreateSteamPipe`, `ConnectToGlobalUser`), obtains interfaces, polls callbacks (`Steam_BGetCallback` / `Steam_FreeLastCallback`), and shuts down (`ReleaseUser`, `BReleaseSteamPipe`). |

## Running tests

### Unit tests (no Steam required)

```sh
./gradlew test
```

The JUnit 5 suite covers:

- `SteamAddressTest` — encoding, parsing, individual-account validation, hello/voice-hello matching, redaction.
- `SteamAdviceTest` — slow-relay advice decisions for host and guest states.
- `SteamVoiceTest` — advertised endpoint validation, guest mod filtering, host/guest bridge reporting.
- `SendRateGuardTest` — send-rate backoff on packet loss/backlog growth and recovery on clean intervals.
- `StreamBridgeTest` — TCP-to-`MessageLink` streaming, backpressure retries, initial messages, teardown.
- `DatagramBridgeTest` — UDP-to-`MessageLink` forwarding, busy drops, host peer filtering, guest sender learning.
- `NativeLayerTest` — JNA vtable dispatch, low-byte `bool` handling, and native struct layouts against fake memory.

### Live Steam and benchmark tests (opt-in)

These tests skip automatically unless enabled via environment variables. They require Steam to be running and signed in on your machine, connect over Steam P2P to your own Steam account, and show **Spacewar** while running:

- **Loopback live test (`SteamLiveTest`):** set `HOPLINE_STEAM_LIVE=1` to test a real 200 KB TCP echo over Steam P2P, small-message RTT, route reporting, and wrong-token rejection.
- **Latency/throughput benchmarks (`SteamBenchTest`, `SteamRawRttTest`):** set `HOPLINE_STEAM_BENCH=1` to measure ping latency under a chunk burst and raw Steam P2P RTT. Optional environment variables for `SteamBenchTest`:
  - `HOPLINE_STEAM_BENCH_BULK_MB` (default `8`)
  - `HOPLINE_STEAM_BENCH_CONFIGS` (default `2048:1024`, format `rateKB:bufferKB[:on|off];...`)
  - `HOPLINE_STEAM_BENCH_DIRECT=1` (compare directly against localhost TCP without Steam)

For manual two-PC testing steps, see `TESTING.md` in the repository.
