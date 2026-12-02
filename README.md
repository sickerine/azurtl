# AzurTL

English for the Japanese PC client of Azur Promilia, built on top of [KiboTL](https://github.com/KiboTL/text)'s translation.

KiboTL's English covers most of the game, but a game update leaves its new lines in Japanese until KiboTL catches up. AzurTL keeps KiboTL's English and fills those gaps:

1. **KiboTL's English**, downloaded from their release package and text repository each time either changes. Like KiboTL's own patcher, AzurTL gives every menu, button and line the exact English KiboTL wrote for that spot, two-line buttons included.
2. **Shared translations** from this repository cover lines KiboTL hasn't translated yet. They're updated automatically whenever the maintainer's PC translates something new, so you don't need anything else.
3. **Your own API key** (optional) translates anything still left with Claude, using the surrounding scene, the speaker and KiboTL's glossary. A name it translates comes out the same in every line that uses it.

It patches the main game text, the menu and button labels, KiboTL's fonts and the startup screen. The original files are backed up before anything changes. `AzurTL.exe` also updates itself: each start checks for a newer release and switches to it.

## Install

1. Update the game through the official launcher, including the download on the title screen, then close the game.
2. Download `AzurTL.exe` from the [latest release](https://github.com/sickerine/azurtl/releases/latest) and open it.
3. Check the game folder (it's found automatically on most PCs) and press **Patch and play**. Windows asks for administrator permission if the game folder needs it.

**Advanced** shows how much of the game is in English and from where, an optional API key, **Add to Steam** and the log.

## Play from Steam

Turn on **Advanced** and press **Add to Steam**. It adds an "Azur Promilia" shortcut that runs `AzurTL.exe play` and restarts Steam so it shows up. To do it by hand, add `AzurTL.exe` as a non-Steam game and set its launch options to `play`.

Pressing Play updates the translation when anything changed, then starts the game. If Steam runs as administrator, there's no permission prompt.

## After a game update

Update through the official launcher as usual, then press Play. Lines that are new in the update stay Japanese until KiboTL or the shared translations cover them, or until your API key translates them.

## Things to know

- AzurTL edits game files, as KiboTL and other translation patches do. The game uses an anti-cheat system; this is your call.
- KiboTL's English isn't copied into this repository. AzurTL downloads it from KiboTL's own repository and releases.
- This repository holds the releases only: `AzurTL.exe` and the shared translations.
- Settings, backups and logs live in `%LOCALAPPDATA%\AzurTL`. To undo the patch, repair the game in the official launcher.

## Commands

| Command | What it does |
| --- | --- |
| `AzurTL.exe` | Opens the window |
| `AzurTL.exe play` | Patch if needed, start the game, wait until it closes |
| `AzurTL.exe patch` | Patch if needed |
| `AzurTL.exe dry-run` | Count what would be translated, without changing anything |
