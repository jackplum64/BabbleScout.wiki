# Installing the mod

## What you need
- A Mac with macOS 12 or newer, Apple silicon or Intel
- Towers of Babble from Steam. BabbleRack 3.2.0 works with Patch 4, versions 253 and 256
- [Python 3.9 or newer](https://www.python.org/downloads/macos/)

## Steps
1. Quit the game.
2. Download [BabbleRack-3.2.0.zip](https://github.com/jackplum64/BabbleScout/releases/download/v3.2.0/BabbleRack-3.2.0.zip) and unzip it in Downloads.
3. The download is not notarized, so macOS will block it. In Terminal, run:

       xattr -dr com.apple.quarantine ~/Downloads/BabbleRack-3.2.0

   This removes the download block from that folder only. Do it only for a download you trust.
4. Double-click **Install-Mod.command**.
5. Start the game from Steam. The plan panel appears on the level selection screen.

## What the installer changes
It adds the mod's files inside the game's application and re-signs the app on your Mac. **Uninstall-Mod.command** removes the mod.

## Extras
- Game in a non-default Steam library: `python3 mod/install.py --game /path/to/TowersOfBabble.app`
- See what is installed and how the mod last started: `python3 mod/install.py --status`
- Run the installer again after every game update.

If something goes wrong, see [Troubleshooting](Troubleshooting).
