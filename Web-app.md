# Web app (legacy)

The first BabbleRack: a page on your Mac that reads the game from your screen or a photo and plans the turn. It never touches the game. It is no longer the main focus.

![Best turn](https://github.com/jackplum64/BabbleScout/raw/main/images/webapp-best-turn.jpg)

## Install
1. Download [BabbleRack-WebApp-2026-12-21.zip](https://github.com/jackplum64/BabbleScout/releases/download/webapp-2026-12-21/BabbleRack-WebApp-2026-12-21.zip) and unzip it.
2. In Terminal: `xattr -dr com.apple.quarantine ~/Downloads/BabbleRack-WebApp`
3. Double-click **Start.command** and keep Terminal open. It opens http://127.0.0.1:8765/.

Needs Python 3.9 or newer. Stop with Control-C.

## Ways to run
- **Start.command**: the normal way, visible only to your Mac.
- **Start-Mac-Watch.command** (macOS 14+, Apple Command Line Tools): draws plans over the game window. It records sessions, including game window images, to a local `devlogs` folder.
- **Start-WiFi.command**: lets a phone on your network use it. No password, so home networks only.

The **Link game** button needs an older mod that is not included.

Next: [Web app guide](Web-app-guide).
