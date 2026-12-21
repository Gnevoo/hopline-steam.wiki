# Voice Chat

When a game session connects over Steam, Hopline Steam also carries **Simple Voice Chat** (`svc`) and **Plasmo Voice** (`plasmo`) over Steam using Hopline 1.1.0's `HoplineVoice` API (`dev.hopline.api.transport.HoplineVoice`).

## How voice flows over Steam

1. **Host advertises voice servers:** When `SteamHost.start(lanPort)` starts hosting, it queries `HoplineVoice.hostEndpoints(lanPort)` for the world's active voice mods and UDP ports, validates the mod IDs (`[a-z0-9-]{1,16}`) and ports (`1..65535`), deduplicates by mod, and appends them to the advertised Steam address (conceptually `;<mod>=<port>`). Any error querying `HoplineVoice` is caught and logged so voice never breaks the game connection.
2. **Guest filters to locally installed mods:** Once the guest's first game TCP connection is bridged over Steam, `SteamGuestTunnel` checks each advertised voice endpoint with `HoplineVoice.installedLocally(mod)` and only opens bridges for voice mods installed on the guest.
3. **Separate Steam connection per voice mod:** For each matching voice mod, the guest opens a separate Steam P2P connection to the host's SteamID64 on virtual port `0x484C` (`20 s` connect timeout), independent of the reliable TCP game stream.
4. **Reliable handshake, then unreliable datagrams:**
   - The guest sends a reliable voice hello: 4-byte magic `HLV1` + 16-byte session token + ASCII mod ID.
   - The host verifies the token and confirms that mod is hosted (`10 s` timeout), then replies with `HLVA`.
   - Waiting for `HLVA` guarantees no unreliable voice packet can overtake the reliable hello.
   - Immediately after `HLVA`, both ends switch that Steam connection to `k_nSteamNetworkingSend_UnreliableNoDelay` (`SEND_UNRELIABLE_NO_DELAY`). Voice datagrams are sent one UDP packet per Steam message (up to 65,507 bytes), and any datagram that cannot go out immediately (`BUSY`) is dropped rather than queued — matching normal UDP voice behavior and preventing audio lag buildup.
5. **Local UDP bridging (`DatagramBridge`):**
   - **Host side:** binds an ephemeral UDP socket on `127.0.0.1` and forwards datagrams only to and from `127.0.0.1:<voiceServerPort>`.
   - **Guest side:** binds `127.0.0.1:<hostVoicePort>` because voice mods dial the same host address (`127.0.0.1`) and UDP port number the game joined. Once the local voice client sends its first datagram, `DatagramBridge` records its local address and delivers incoming voice datagrams back to it.

## Local port busy behavior on the guest

Because the guest must bind `127.0.0.1` on the exact UDP port the host's voice server uses, another program (or another local Minecraft instance) may already hold that port on the guest's PC.

If binding `127.0.0.1:<port>` fails:

- Hopline Steam logs a warning:
  `Steam guest: voice (<mod>) skipped, local UDP port <port> is in use: ...`
- Voice over Steam is skipped for that mod only.
- The game connection and any other voice mod on a different port continue unaffected.

*(For the same reason, running both host and guest with voice mods on the same PC collides on that UDP port.)*

## What host and guest status shows

- **Host (`HoplineVoice.reportHostBridge`):** When a guest voice bridge opens or closes on the host, Hopline Steam reports it under route type `"steam"`. Hopline's **World status** screen updates the **Voice** row with the active count via Steam — for example:
  `Simple Voice Chat (UDP 24454, 1 via Steam)`
- **Guest (`HoplineVoice.reportGuestBridge`):** When a guest voice bridge starts or stops, Hopline Steam reports the mod and port to Hopline. Hopline marks that voice mod active in its voice status line (for example, `Simple Voice Chat ✔`) and prints the one-time guest voice notice in chat once in the world.

## Logs

- Host: `Steam: hosting on Steam P2P (voice: ...)` and `Steam: guest voice (<mod>) carried to UDP port <port>`
- Guest: `Steam guest: voice (<mod>) carried on UDP port <port>`
- If the host does not accept the voice hello: `Steam guest: the host did not accept voice (<mod>)`
- If the guest requests a voice mod the host is not serving: `Steam host: voice for <mod> requested but not hosted; closed`
