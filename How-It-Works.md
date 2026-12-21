# How It Works

Hopline Steam plugs into Hopline's public **transport API v1** (`dev.hopline.api.transport`) without modifying Hopline's core networking or touching any Minecraft classes.

```mermaid
flowchart TD
    A["Guest joins with hop1: invite"] --> B["Phase 1: Direct TCP probes in parallel<br/>(LAN, Tailscale, UPnP — 2.5 s)"]
    B -->|Answered| C["Direct Minecraft TCP"]
    B -->|No answer| D["Phase 2: Hopline P2P (15 s) + Steam (25 s budget)<br/>started in parallel"]
    D -->|Direct P2P succeeds| E["Direct Hopline P2P<br/>(Steam attempt cancelled)"]
    D -->|P2P relayed or failed| F["Phase 3: Wait for Steam<br/>(Steam P2P ICE or Valve SDR)"]
    F -->|Steam connects + HLS1 token verified| G["Local TCP proxy (127.0.0.1)<br/>over Steam connection"]
    F -->|Steam unavailable / timed out| H["Fallback to Hopline P2P relay"]
```

## Registration and runtime API check

Each loader entrypoint (`HoplineSteamFabric` on Fabric, `HoplineSteamNeoForge` on NeoForge) calls `SteamTransportProvider.registerChecked()` during client initialization:

1. **Linkage and API version check:** If Hopline is older than `1.1.0` and lacks `dev.hopline.api.transport`, catching `LinkageError` logs an error and aborts cleanly instead of crashing. Otherwise it checks `HoplineTransports.API_VERSION >= 1` (`NEEDS_API = 1`).
2. **Opt-out flag:** If `-Dhopline.steam=off` is set, registration is skipped and no Steam code is loaded.
3. **Registration:** Registers `SteamTransportProvider` (`type = "steam"`, `displayName = "Steam"`) through `HoplineTransports.register(...)`. Loading the mod does not connect to Steam; the Steam pipe is only opened when a world is hosted or joined over Steam.

## Advertised Steam address format

When a host shares a world, Hopline calls `startHosting(lanPort)`. Hopline Steam opens a Steam P2P listen socket on virtual port `0x484C` (chosen so it does not collide with other app-480 mods running on the same account) and publishes one `steam` transport entry into the `hop1:` invite.

Conceptually, the advertised address contains:

- The host's **SteamID64** (validated as a public-universe individual Steam account).
- A random **16-byte per-session token** generated with `SecureRandom` and encoded as base64url without padding.
- Optional **voice endpoints** discovered from `HoplineVoice.hostEndpoints(lanPort)`, appended as `;<mod>=<udp-port>` entries (for example `;svc=<port>` or `;plasmo=<port>`).

The address object's `toString()` always returns a redacted placeholder so neither the SteamID nor the session token is printed to logs.

## Connection and token handshake

Knowing a player's SteamID64 is not enough to reach their Minecraft world. Every incoming Steam connection must prove it has the active invite's token:

1. The guest calls `ConnectP2P` to the host's SteamID64 on virtual port `0x484C` and waits until the connection reaches `CONNECTED` (budget: `25 s` on initial join, `30 s` for any subsequent TCP connection on the same tunnel).
2. On the host, a callback pump thread polls `Steam_BGetCallback` every 10 ms. On a `SteamNetConnectionStatusChangedCallback_t` (callback `1221`) in `CONNECTING` state for the active listen socket, the host calls `AcceptConnection` and waits up to `30 s` for the connection to finish establishing.
3. Once connected, the guest sends a reliable hello message: the 4-byte magic `HLS1` followed by the 16-byte session token.
4. The host waits up to `10 s` for the first message and compares the token using constant-time comparison (`MessageDigest.isEqual`).
   - If the token is missing or wrong, the host logs a warning and closes the Steam connection (`CloseReason.BAD_HELLO`, code `1003`) without ever touching the world's LAN port.
   - If the token matches, the host opens a TCP socket to `127.0.0.1:<lanPort>` (3-second connect timeout) and starts a `StreamBridge`.
5. On the guest, `SteamGuestTunnel` binds a local TCP server socket on `127.0.0.1` (ephemeral port) and returns that port to Hopline so Minecraft connects to `127.0.0.1:<localPort>`.

## Data path, SDR fallback, and send-rate guard

- **TCP-over-Steam framing (`StreamBridge`):** Each Minecraft TCP connection maps to one Steam P2P connection (`TCP_NODELAY` enabled on local sockets). Reads up to 64 KiB are sent with `k_nSteamNetworkingSend_ReliableNoNagle`. If Steam's send buffer returns `k_EResultLimitExceeded`, the sender waits 2 ms and retries for up to 30 seconds. The receive thread polls every 0.5 ms when idle and checks link health every 100 ms.
- **Direct ICE vs. Valve SDR fallback:** Hopline Steam calls `InitRelayNetworkAccess` when opening the Steam pipe and leaves Steam's `P2P_Transport_ICE_Enable` at Steam's default unless overridden with `-Dhopline.steam.ice`. That means your own Steam networking settings decide whether direct peer-to-peer connections may share IP addresses; when direct NAT traversal is blocked or IP sharing is disallowed, Steam automatically routes the connection through Valve's Steam Datagram Relay (SDR) network.
- **Send buffer and adaptive rate guard (`SendRateGuard`):** SteamNetworkingSockets defaults to a fixed 256 KB/s send rate, which stalls chunk bursts on join. Hopline Steam configures a 1 MiB global send buffer (configurable via `-Dhopline.steam.sendBufferKb`) and a default 2048 KB/s (2 MiB/s) send rate (configurable via `-Dhopline.steam.rate`). Every 3 seconds, `SendRateGuard` inspects each connection's real-time status:
  - If either side's packet delivery quality drops to 97% or below (more than 3% loss), or the reliable queue exceeds 64 KiB and grows two checks in a row while sending below 80% of the current rate, the connection's rate is reduced by 30% (down to a 256 KB/s floor, or the configured cap if lower).
  - Clean intervals raise the rate by 10% back up to the cap.
- **Windows timer resolution:** While the Steam connection is open on Windows, Hopline Steam requests a 1 ms OS timer period (`timeBeginPeriod(1)`) so 0.5 ms bridge idle waits do not stretch to Windows' default 15.6 ms tick, and restores it on disconnect (disable with `-Dhopline.steam.timer=off`).

## Route ordering and slow-relay advice

Hopline's `TransportConnector` coordinates route order:

1. Direct TCP (`lan`, `tailscale`, `upnp`) runs first (`2.5 s` batch wait).
2. Hopline P2P (`15 s` timeout) and registered add-on routes (`25 s` default budget) start together.
3. A direct P2P connection wins immediately and cancels Steam.
4. A relayed P2P connection is held as a fallback while Hopline waits for Steam; if Steam connects, the P2P relay is closed and Minecraft uses Steam.

When a session still ends up on a slow Hopline relay, Hopline calls `SteamTransportProvider.slowRelayAdvice(ctx)`:

- **Guest without Steam:** suggests opening Steam and rejoining.
- **Guest with Steam, host did not offer Steam:** suggests asking the host to open Steam and rejoin.
- **Both sides had Steam, yet Steam failed to connect:** logged only (`logOnly = true`), no UI popup.
- **Host without Steam:** shows a status-screen section listing the slow players and a chat line suggesting opening Steam.
- **System unsupported (e.g. 32-bit JVM):** returns no advice.

## Steam pipe lifetime

`SteamService` reference-counts active hosts and guest tunnels (`acquire()` / `release()`). When the last user releases the pipe, Hopline Steam waits `1.5 s` so closing packets flush and bridge threads finish their final native call, then calls `ReleaseUser` and `BReleaseSteamPipe`. Steam stops showing "Spacewar" once the pipe is released.
