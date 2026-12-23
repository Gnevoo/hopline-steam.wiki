# Hopline Steam

> **Hopline Steam is not affiliated with, endorsed, or sponsored by Valve Corporation. Steam and the Steam logo are trademarks of Valve Corporation.**

**Hopline Steam** is an optional client-side add-on for [Hopline](https://github.com/Gnevoo/hopline) that adds a `steam` transport through Hopline's public transport API v1 (`dev.hopline.api.transport`). It carries connections over **Steam P2P** (with NAT traversal) and falls back to **Valve's Steam Datagram Relay (SDR)** network when no direct path is possible.

## When it helps

Hopline already connects friends through LAN, Tailscale, UPnP port mapping, direct peer-to-peer UDP hole punching, and encrypted relays. When strict firewalls or symmetric NAT block direct paths and Hopline's own P2P only reaches the host through a relay, Hopline Steam gives players an alternative route through Steam's P2P and SDR network, which is often faster and smoother than a rate-limited public relay.

- **Completely optional:** Hopline works on its own without Hopline Steam. Installing the add-on does not change how Hopline connects when a direct LAN, UPnP, Tailscale, or direct P2P path succeeds.
- **Per-player opt-in:** Each Steam route connects one guest to the host. Guests who do not have Hopline Steam or do not have Steam open simply keep using Hopline's built-in routes.
- **Unofficial:** Hopline Steam is not an official Steam game and does not bundle any Steamworks SDK binaries. It talks to the Steam client already installed on your machine using Valve's public test app ID **480** ("Spacewar"). See [Spacewar (App 480)](Spacewar-App-480) before installing.

## Requirements

| Requirement | Details |
|---|---|
| **Hopline** | `1.1.0` or newer (`>=1.1.0 <2`, transport API v1) |
| **Loaders & Minecraft** | **Fabric** (`fabricloader >=0.15.0`, Minecraft `>=1.20`) **NeoForge** (Minecraft `>=1.21`) or **Forge** (Minecraft 1.20.1, since 1.0.1). One `.jar` per loader covers every supported Minecraft version of that loader. |
| **Kotlin runtime** | **Fabric:** Fabric Language Kotlin (plus Fabric API, which Hopline requires). **NeoForge:** Kotlin for Forge `>=5`. **Forge 1.20.1:** Kotlin for Forge 4. |
| **Java** | 64-bit Java 17 or newer (`>=17` in mod metadata; 64-bit JVM is required to load the Steam client library). |
| **Steam** | Steam installed, **running, and signed in** on the host and on each guest who wants to connect through Steam, each on their own Steam account (accounts do not need to be Steam friends). |
| **Operating system** | Library lookup supports Windows, Linux (native Steam; Flatpak may not work), and macOS. Tested on Windows so far. |

## Wiki pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Installing for host and guests, invite changes, route order, and verifying Steam is in use |
| [How It Works](How-It-Works) | Transport API v1 registration, address format, token handshake, SDR fallback, send-rate guard, and route ordering |
| [Spacewar (App 480)](Spacewar-App-480) | Honest explanation of app ID 480, Steam status, risks, and why this stays a separate add-on |
| [Voice Chat](Voice-Chat) | Simple Voice Chat and Plasmo Voice over Steam, unreliable datagrams, port-busy handling, and status display |
| [Configuration](Configuration) | JVM system properties read by Hopline Steam and relevant Hopline flags |
| [For Developers](For-Developers) | Building from source, JNA `steamclient` loading, and unit/live tests |
| [Troubleshooting](Troubleshooting) | Diagnosing common errors from status messages and logs |
| [FAQ](FAQ) | Short answers to frequently asked questions |

## Links

- Source: <https://github.com/Gnevoo/hopline-steam>
- Issues: <https://github.com/Gnevoo/hopline-steam/issues>
- Hopline wiki: <https://github.com/Gnevoo/hopline/wiki>
- Discord: <https://discord.gg/bYCJXYBxtj>
- Ko-fi: <https://ko-fi.com/lxgnzlz05>
- License: MIT
