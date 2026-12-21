# Troubleshooting

Check the **World status** screen (**Esc → Invite friends**) on the host and `logs/latest.log` (look for the `Hopline Steam` and `Hopline` loggers) when diagnosing issues.

## Status screen says "Steam not running"

- Steam is installed, but Hopline Steam could not find a running Steam process:
  - **Windows:** checks `HKCU\Software\Valve\Steam\ActiveProcess\pid` for a live process.
  - **Linux:** checks `~/.steam/steam.pid` for a live process.
- Start Steam, wait for it to finish signing in, and reopen **Invite friends** (status is cached for 2 seconds). If you were already sharing a world, stop sharing and share again so the invite includes a `steam` entry.
- On Linux, if you use Flatpak Steam, `~/.steam/steam.pid` may not exist outside the sandbox; native Steam is recommended.

## Status screen says "Steam not signed in"

- Steam is running, but `ConnectToGlobalUser` failed or `ISteamUser::BLoggedOn` returned false (or Steam returned a zero SteamID).
- Sign in to your Steam account in the Steam client (make sure it is not stuck on the login screen or offline without a signed-in user), then share or join again.

## Status screen says "Steam not installed"

- Hopline Steam could not find or load the Steam client library at the expected install paths:
  - **Windows:** registry `ActiveProcess\SteamClientDll64`, registry `SteamPath` + `steamclient64.dll`, or `C:\Program Files (x86)\Steam\steamclient64.dll`
  - **Linux:** `~/.steam/sdk64/steamclient.so`, `~/.steam/steam/linux64/steamclient.so`, `~/.local/share/Steam/linux64/steamclient.so`, or `~/.var/app/com.valvesoftware.Steam/.local/share/Steam/linux64/steamclient.so`
  - **macOS:** `~/Library/Application Support/Steam/Steam.AppBundle/Steam/Contents/MacOS/steamclient.dylib`
- Install Steam normally (or launch Steam once so it populates its registry keys on Windows).

## Status screen says "not supported on this system"

This appears when:

- **32-bit Java is in use:** Hopline Steam requires 64-bit Java (`Native.POINTER_SIZE == 8`). Switch your Minecraft launcher to a 64-bit Java runtime.
- **Steam client interface mismatch or load error:** your installed Steam client did not expose a supported `ISteamClient` (`020`–`023`), `SteamNetworkingSockets012`, or `SteamNetworkingUtils004` interface, or an unexpected native error occurred. Update Steam and check `logs/latest.log`.

## Hopline Steam does not load or logs a version error

Look in `logs/latest.log` at startup for either of these errors:

- `Hopline Steam needs Hopline 1.1.0 or newer (transport API 1): ...`
- `Hopline Steam needs Hopline transport API 1 or newer (this Hopline has ...)`

Update **Hopline** to `1.1.0` or newer (matching your Minecraft version and loader). Also confirm you did not pass `-Dhopline.steam=off` (which logs `Steam transport off (hopline.steam=off)`).

## Guest log says "Join: Steam offered but not available here"

- The host included a Steam entry in the invite, but on the guest's machine `SteamTransportProvider.status()` returned `UNAVAILABLE` (Steam not installed, not running, or unsupported).
- Open Steam and sign in on the guest's PC, then join again.

## Steam route is not used even though both players have Steam

This is often expected behavior:

- **A direct route already won:** Check the guest's `latest.log` for `Join: direct path ok via lan` (or `upnp` / `tailscale`) or `Join: P2P is direct; dropping the add-on route attempts`. Hopline prefers direct LAN/UPnP/Tailscale and direct Hopline P2P over Steam.
- **To test Steam directly:** Launch the guest with `-Dhopline.transports=steam`.
- **Host did not advertise Steam:** Check the host's **World status** screen — if it does not say `Steam: ready`, or if the host set `-Dhopline.host.transports=...` without `steam`, no `steam` entry is in the invite.
- **Host could not open listen socket:** If the host log shows `Steam: could not open a P2P listen socket`, restart Steam on the host and re-share the world.

## Connection times out or fails while connecting via Steam

Look for `Steam guest: connection ended after ...` or `Steam guest: not connected after ...` in `logs/latest.log`. The log includes the last connection state (`connecting`, `finding route`, `closed by peer`, `problem detected locally`), the Steam end-reason code (`1000..1999` = Hopline close reason, `3000..3999` = Steam local problem, `4000..4999` = Steam remote problem, `5000..5999` = Steam misc), and the relay network status (`100` = ready).

Common causes:

- **Firewall or VPN blocking Steam networking:** Allow Steam and Java (`javaw.exe` / `java`) through your firewall.
- **Relay network not ready yet:** On a freshly opened Steam client, Valve's relay config takes a few seconds to fetch. Wait a few seconds and retry joining.
- **Wrong or stale invite token:** If the host log shows `Steam host: a connection did not send the invite's token; closed` (close code `1003`), the guest is using an outdated or modified invite. Copy a fresh invite from the host.
- **Host's LAN port unreachable:** If the host log shows `Steam host: could not open the world's LAN port <port>` (close code `1004`), the world was closing or another mod interfered with the LAN port. Reopen and re-share the world.
- **Both sides had Steam, yet fell back to relay:** The guest's log records `hopline.steam.hint.log_failed` (`Steam was available on both sides but did not connect; using the relay`). Check the preceding `Hopline Steam` log lines for the exact end reason.

## High ping or lag over Steam

Check the periodic status lines in `logs/latest.log` (logged 5 seconds after connecting and every 60 seconds):

```text
Steam guest connection: Steam relay, ping <N> ms, quality <L>/<R>, out <N> KB/s (rate <N> KB/s), queued <N> KB, queue <N> ms
```

- **Direct vs. Valve relay:** By default, Steam follows your Steam client's own networking/IP-sharing setting. If your Steam settings disallow sharing IPs with non-friends, traffic goes through Valve's SDR relays. If you trust the peer and want Steam to attempt direct ICE, you can adjust your Steam client's networking setting or pass `-Dhopline.steam.ice=6` (or `0` to force relays).
- **Adaptive send-rate backoff:** If the log shows `Steam: send rate <old> -> <new> KB/s (packet loss ...)` or `(queue growing ...)`, `SendRateGuard` lowered the send rate to prevent buffer bloat on a congested uplink. On a very slow uplink you can set a lower cap with `-Dhopline.steam.rate=<KB/s>` (for example `-Dhopline.steam.rate=512`).

## Voice chat does not work over Steam

- **Port already in use on the guest:** Look for `Steam guest: voice (<mod>) skipped, local UDP port <port> is in use` in the guest's `latest.log`. Close whatever program is using that UDP port on the guest's PC (or change the host's voice port if using Plasmo Voice) and rejoin.
- **Voice mod missing on one side:** Both the host and the guest must have the same voice mod (`Simple Voice Chat` or `Plasmo Voice`) installed.
- **Voice hello not accepted:** Look for `Steam guest: the host did not accept voice (<mod>)` or `Steam host: voice for <mod> requested but not hosted; closed`.

## Reporting an issue

When asking for help on [Discord](https://discord.gg/bYCJXYBxtj) or opening an issue on [GitHub Issues](https://github.com/Gnevoo/hopline-steam/issues), include:

- Your Minecraft version, loader (Fabric or NeoForge), Hopline version, and Hopline Steam version.
- Your operating system.
- Relevant `Hopline Steam` and `Hopline` lines from both host and guest `logs/latest.log` (never share full invite codes, session tokens, or private IP addresses).
