# FAQ

### Do I need Hopline Steam to use Hopline?
No. Hopline Steam is completely optional. Hopline works on its own with LAN, Tailscale, UPnP, direct P2P hole punching, and its own encrypted relays.

### Do both the host and guests need Hopline Steam and Steam?
The host needs Hopline 1.1.0+, Hopline Steam, and Steam running and signed in to advertise a `steam` route. Every guest who wants to connect through Steam also needs Hopline 1.1.0+, Hopline Steam, and Steam running and signed in on their own Steam account. Guests who do not have Hopline Steam or do not have Steam open can still join the same world through Hopline's built-in routes.

### Do we need to be Steam friends?
No. Each player needs their own signed-in Steam account, but players do not need to be friends on Steam. (Your Steam client's own networking/IP-sharing setting determines whether non-friends use direct ICE or Valve's SDR relays.)

### Can Fabric and NeoForge players connect to each other over Steam?
Yes, as long as everyone is on the same Minecraft version and compatible gameplay mods. Both loaders run the same Hopline Steam protocol and invite format.

### Why is there only one jar per loader instead of one per Minecraft version?
Hopline Steam uses only Hopline's public transport API v1 (`dev.hopline.api.transport`), JNA, SLF4J, and the loader entrypoint — it touches no Minecraft classes. One Fabric jar works on Minecraft `>=1.20` (with Hopline 1.1.0+) and one NeoForge jar works on Minecraft `>=1.21` (with Hopline 1.1.0+).

### Why does Steam say I am "Playing Spacewar"?
Hopline Steam uses Valve's public test app ID **480 ("Spacewar")** to access Steam's networking interfaces through your installed Steam client. This appears only while you are actively hosting or joined through Steam, and clears about 1.5 seconds after you stop hosting or leave the world. See [Spacewar (App 480)](Spacewar-App-480).

### Does Hopline Steam bundle Steamworks or any Valve DLLs?
No. It contains no Steamworks SDK, no `steam_api`, and no native binaries. It loads the Steam client library your Steam installation already provides (`steamclient64.dll`, `steamclient.so`, or `steamclient.dylib`) via JNA.

### Can anyone with my SteamID join my world?
No. Each hosted session generates a random 16-byte token that is placed inside the `hop1:` invite. A connecting peer must send that exact token (`HLS1` + token) as its first message, checked in constant time on the host. Connections without the right token are closed before the world's LAN port is ever contacted.

### Does Hopline Steam hide my IP address?
By default, Hopline Steam leaves `P2P_Transport_ICE_Enable` at Steam's default, so your own Steam client networking setting decides whether direct connections may share IP addresses; otherwise Steam routes traffic through Valve's SDR relays, which hide peer IPs. To force relays only, add `-Dhopline.steam.ice=0` to your JVM arguments. Note that Hopline's own direct routes (LAN, UPnP, direct P2P) still run before Steam unless you restrict transports.

### Why wasn't Steam used when I joined my friend?
Hopline tries direct LAN, Tailscale, and UPnP first, then runs its own P2P alongside Steam. If a direct LAN/UPnP/Tailscale path or a direct Hopline P2P path succeeds, Hopline uses that direct path and cancels Steam. Steam is used when Hopline's P2P falls back to a relay or fails. To test Steam specifically, pass `-Dhopline.transports=steam` on the guest.

### Does voice chat work over Steam?
Yes. Both **Simple Voice Chat** and **Plasmo Voice** are carried over separate, unreliable, no-delay Steam connections when the game connects through Steam. See [Voice Chat](Voice-Chat).

### How do I turn off the "Your connection may be slow" Steam hints?
Click **Don't show again** in chat or on the host's **World status** screen, or run `/hopline hint off steam` in chat.

### How do I disable Hopline Steam without removing the jar?
Add `-Dhopline.steam=off` to your Minecraft launcher's JVM arguments.

### Does Hopline Steam work on Linux and macOS?
The library paths and native environment handling for Windows, Linux, and macOS are implemented in `SteamLocator.kt`, though it has only been tested on Windows so far. On Linux, native Steam is recommended because Flatpak Steam's sandbox may prevent `~/.steam/steam.pid` detection or IPC.

### What if Valve restricts app ID 480 in the future?
If Valve changes or restricts app ID 480, the Steam route may stop working, but Hopline itself continues working normally with LAN, Tailscale, UPnP, direct P2P, and relays. You can uninstall Hopline Steam or pass `-Dhopline.steam=off` at any time.
