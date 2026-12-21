# Spacewar (App 480)

> **Hopline Steam is not affiliated with, endorsed, or sponsored by Valve Corporation. Steam and the Steam logo are trademarks of Valve Corporation.**

Hopline Steam is open about how it connects to Steam's networking layer. Please read this page before deciding whether to install it.

## What app ID 480 is

Steam's networking interfaces require an application ID when a process attaches to the local Steam client. Hopline Steam is not an official Steam game and does not have its own Steam App ID, so it identifies itself as **app ID 480 ("Spacewar")** — Valve's public Steamworks test application. Many unofficial mods and networking tools use app ID 480 for the same reason.

When Hopline Steam opens a connection to Steam, it sets `SteamAppId=480` and `SteamGameId=480` in the native process environment before loading the Steam client library already installed on your machine.

## What this means in practice

- **Steam shows you as "Playing Spacewar":** While you are hosting a world through Steam or connected to a host through Steam, your Steam profile and friends list show you playing **Spacewar**.
- **Only while needed:** Loading Minecraft with the add-on installed does **not** trigger Spacewar. Hopline Steam opens its Steam pipe only when a world is actively shared or joined over Steam, and releases it **1.5 seconds** after hosting stops or you leave the world, at which point the Spacewar status clears.
- **Steam must be running and signed in:** Both the host and each guest who wants to use the Steam route must have the Steam desktop client open and signed in to their own account. If Steam is closed or signed out, Hopline Steam stays inactive and Hopline uses its built-in routes.
- **No Steam files are shipped:** Hopline Steam does not redistribute `steam_api`, the Steamworks SDK, or any Valve binaries. It loads your existing Steam installation's `steamclient` library at runtime via JNA.
- **Isolated virtual port:** Hopline Steam listens and connects on virtual port `0x484C` so it does not collide with other mods that also use app ID 480 on the same account.

## Risks and why this is a separate add-on

Valve's Steam Datagram Relay (SDR) documentation describes the relay network as a service intended for games distributed on Steam. Because app ID 480 is Valve's public test app and not controlled by this project:

- **Valve could change, rate-limit, or restrict app ID 480 at any time.** If that happens, the Steam route in Hopline Steam could stop working without warning.
- **Hopline keeps working without it.** This is the reason Steam support lives in an optional, separate add-on rather than inside Hopline itself. Even if app ID 480 stops working or you uninstall Hopline Steam, Hopline continues to work with LAN, Tailscale, UPnP, direct P2P hole punching, and its own relays.

Use Hopline Steam at your own discretion. If you want to keep it installed but disable it temporarily, add `-Dhopline.steam=off` to your JVM arguments.
