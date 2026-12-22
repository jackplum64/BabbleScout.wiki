# Troubleshooting

**"Apple could not verify…", or a file is "damaged".** Run the `xattr` command for that download, shown on its install page.

**The installer is refused.** Allow Terminal under System Settings → Privacy & Security → App Management, then run it again.

**The installer asks for Python.** Install Python 3.9 or newer from python.org.

**No plan panel in the game.** Start the game from Steam. Run `python3 mod/install.py --status` in the mod folder to see what is installed and how it last started. After a game update, run the installer again.

**F-keys do nothing.** Hold Fn, or change the keys under Keybindings.

**Advice is hidden.** Press F8, or F9 for the plan panel.

**Web app: port already in use.** Run `python3 server.py --port 0`.

**Web app: "No picture".** Allow your browser under Screen & System Audio Recording, quit the browser fully, reopen it and choose Watch window again.

**Web app: it won't load from the HTML file.** Start it with Start.command or server.py.
