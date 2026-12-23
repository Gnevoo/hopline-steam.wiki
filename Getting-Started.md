# Getting Started

Hopline Steam is a client-side add-on installed alongside Hopline on both the host and each guest who wants to use the Steam route. Guests without Hopline Steam (or without Steam open) can still join the same world through Hopline's built-in routes.

## 1. Install on host and guests

1. Make sure **Hopline 1.1.0 or newer** (and its dependencies: Fabric API + Fabric Language Kotlin on Fabric, or Kotlin for Forge on NeoForge and Forge) is installed. Forge 1.20.1 needs Hopline 1.1.1 or newer.
2. Download the jar matching your loader:
   - **Fabric:** `hopline-steam-1.0.1-fabric.jar` (Minecraft `>=1.20`, Fabric Loader `>=0.15.0`, Java 17+)
   - **NeoForge:** `hopline-steam-1.0.1-neoforge.jar` (Minecraft `>=1.21`, Kotlin for Forge `>=5`)
   - **Forge:** `hopline-steam-1.0.1-forge.jar` (Minecraft 1.20.1, Kotlin for Forge 4)
   There is one jar per loader for all supported Minecraft versions.
3. Put the jar in your Minecraft `mods` folder.
4. Make sure **Steam** is installed, running, and signed in to each player's own account on the host and on every guest who wants to connect via Steam. Players do not need to be Steam friends.

When Minecraft launches, `logs/latest.log` confirms the add-on registered:

```text
Steam transport enabled (app 480); used only when Steam is running
```

## 2. Host a world

1. Open your singleplayer world and press **Esc → Invite friends** (or run `/hopline invite`).
2. In Hopline's **World status** screen, a **Steam** line appears below the LAN, UPnP, and P2P lines:
   - **`ready`** — Steam is open, signed in, and hosting a Steam P2P listen socket for this world.
   - A specific reason (such as **`Steam not running`**, **`Steam not signed in`**, **`Steam not installed`**, or **`not supported on this system`**) — Steam is skipped and Hopline hosts with its other routes.
3. Copy the `hop1:` invite code and send it to your friends as usual. When Steam is ready, the invite automatically includes a `steam` transport entry alongside Hopline's built-in entries.

While your world is shared through Steam, your Steam client shows you as playing **Spacewar**. When you close the world, Hopline Steam stops hosting and releases its Steam connection after 1.5 seconds, clearing the Spacewar status.

## 3. Join as a guest

1. Open **Multiplayer → Direct Connection** (or **Add Server**), paste the `hop1:` invite code, and join as usual.
2. Hopline chooses the route automatically:
   - **Direct TCP first:** Hopline probes LAN, Tailscale, and UPnP in parallel (2.5-second wait). If any direct path answers, Minecraft connects directly and Steam is never opened.
   - **P2P and Steam in parallel:** If no direct TCP path answers, Hopline starts its own P2P attempt (15-second timeout) and Hopline Steam (25-second budget) at the same time.
   - **Direct P2P wins:** If Hopline's own P2P opens a direct UDP path, it wins and the Steam attempt is cancelled.
   - **Steam beats a P2P relay:** If Hopline's P2P only reaches the host through a relay (or fails), Hopline waits for Steam within its 25-second budget. If Steam connects, Hopline switches to Steam and closes the P2P relay session. If Steam does not connect, Hopline stays on its P2P relay.

While the guest is connected through Steam, the guest's Steam client also shows **Spacewar**, clearing about 1.5 seconds after leaving the world.

## How to tell Steam is in use

- **Join screen:** When Hopline waits on Steam after the direct and P2P phases, the connecting screen shows that it is connecting through **Steam**.
- **In-game chat (guest):** About 3 seconds after the world finishes loading, Hopline prints a summary line in chat:
  - `Connected through Steam (direct) · <N> ms`
  - `Connected through Steam (Valve relay) · <N> ms`
- **World status screen (host):**
  - The invite section lists **Steam: ready**.
  - When a guest connects with a supported voice mod over Steam, the **Voice** row counts it (for example, `Simple Voice Chat (UDP 24454, 1 via Steam)`).
- **Logs (`logs/latest.log`, logger `Hopline Steam`):**
  - Host: `Steam: hosting on Steam P2P`, `Steam host: incoming connection accepted`, `Steam: guest connected (direct)` or `(via Steam relay)`.
  - Guest: `Steam guest: connecting to the host (...)`, `Steam: connected to the host (direct)` or `(via Steam relay)`.
  - Both sides log a detailed status line 5 seconds after connecting and every 60 seconds while connected:
    `Steam guest connection: direct, ping <N> ms, quality <L>/<R>, out <N> KB/s (rate <N> KB/s), queued <N> KB, queue <N> ms`
- **Hopline log (`Hopline` logger on the guest):**
  - `Join: Steam connecting alongside P2P`
  - `Join: P2P runs through the relay; waiting for the add-on routes first`
  - `Join: connected through Steam after <N> ms`

## Slow-relay hints

If a session ends up on a slow Hopline relay (a public relay, or an own relay that is rate-limited, throttled for over 10 seconds, or above 400 ms RTT), Hopline asks Hopline Steam whether opening Steam could help:

- A **guest without Steam** sees a toast and chat line suggesting they open Steam and rejoin.
- A **guest with Steam whose host did not offer Steam** sees a toast and chat line suggesting they ask the host to open Steam and rejoin.
- A **host without Steam** sees a chat line and a section on the **World status** screen listing the players on the slow relay.

Click **Don't show again** in chat or on the status screen — or run `/hopline hint off steam` — to disable these hints permanently.

## Testing Steam on its own

To force a guest to try only the Steam route (skipping LAN, UPnP, Tailscale, and Hopline P2P), pass `-Dhopline.transports=steam` in the guest's JVM arguments. See [Configuration](Configuration).
