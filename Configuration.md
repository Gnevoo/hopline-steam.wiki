# Configuration

Hopline Steam has no config file and requires no setup for normal play. All tuning is done through optional JVM system properties (`-Dname=value`) added to your Minecraft launcher's JVM arguments.

## JVM system properties read by Hopline Steam

| Property | Default | Description |
|---|---|---|
| `-Dhopline.steam=off` | Unset *(enabled)* | Disables the Steam transport completely (case-insensitive check for `off`). The add-on stays installed, registers nothing with Hopline, loads no Steam library, and logs `Steam transport off (hopline.steam=off)`. |
| `-Dhopline.steam.rate=<KB/s>` | `2048` *(2 MiB/s)* | Sets the Steam send rate cap in KB/s (`SendRateMin` and `SendRateMax`). Values are clamped to `128`–`102400` KB/s (`128 KB/s` to `100 MiB/s`). While a connection is active, `SendRateGuard` may temporarily lower the per-connection rate down to `256 KB/s` (or the configured cap if lower) on packet loss or backlog growth, then step it back up to this cap. |
| `-Dhopline.steam.ice=<int>` | Unset *(uses Steam's own setting)* | Overrides SteamNetworkingSockets' `P2P_Transport_ICE_Enable` setting: `0` = off (always use Valve SDR relays, never share IP directly), `2` = private addresses only, `4` = public addresses only, `6` = both private and public addresses. When unset, your own Steam client networking setting decides whether direct P2P may share IP addresses. |
| `-Dhopline.steam.sendBufferKb=<KB>` | Unset *(1024 KiB = 1 MiB)* | Overrides SteamNetworkingSockets' global `SendBufferSize` in KiB (`value * 1024` bytes). |
| `-Dhopline.steam.timer=off` | Unset *(1 ms timer on Windows)* | Windows only. Prevents Hopline Steam from calling `winmm.timeBeginPeriod(1)` while Steam is open, keeping Windows' default 15.6 ms timer tick. Intended for benchmarks. |

## Related Hopline flags and commands

These are read by **Hopline** itself (not by Hopline Steam), and are useful when using or testing the add-on:

| Flag / Command | Effect |
|---|---|
| `-Dhopline.transports=steam` | On a **guest**, tells Hopline to try only the `steam` transport from an invite (skips LAN, Tailscale, UPnP, and Hopline P2P). Useful for testing Hopline Steam in isolation. |
| `-Dhopline.host.transports=<list>` | On a **host**, restricts which non-P2P transports Hopline publishes (comma-separated list of transport types; include `steam` if you want the host to keep advertising Steam when using this flag). |
| `/hopline hint off steam` | In-game command that permanently disables Hopline Steam's slow-relay hints for this client (same as clicking **Don't show again**). |
