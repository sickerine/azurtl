# AzurTL

English for the Japanese PC client of Azur Promilia, built on top of [KiboTL](https://github.com/KiboTL/text)'s translation.

KiboTL's English covers most of the game, but a game update leaves its new lines in Japanese until KiboTL catches up. AzurTL keeps KiboTL's English and fills those gaps:

1. **KiboTL's English** is downloaded from their text repository each time it changes, so their fixes arrive as soon as they commit them, before their next release.
2. **Shared translations** from this repository cover lines KiboTL hasn't translated yet. They're published once per game update, so you don't need anything else.
3. **Your own API key** (optional) translates anything still left with Claude, using the surrounding scene, the speaker and KiboTL's glossary.

It patches the main game text, the menu and button labels, and the startup screen. The original files are backed up before anything changes.

## Install

1. Update the game through the official launcher, including the download on the title screen, then close the game.
2. Download `AzurTL.exe` from the [latest release](https://github.com/sickerine/azurtl/releases/latest) and run it.
3. It finds the game folder, asks for an optional API key, and patches the game. Windows asks for administrator permission if the game folder needs it.

## Play from Steam

In Steam, choose **Games → Add a Non-Steam Game to My Library**, pick `AzurTL.exe`, then open the shortcut's **Properties** and set **Launch Options** to `play`.

Pressing Play updates the translation when anything changed, then starts the game. If Steam runs as administrator, there's no permission prompt.

## After a game update

Update through the official launcher as usual, then press Play. Lines that are new in the update stay Japanese until KiboTL or the shared translations cover them, or until your API key translates them.

## Things to know

- AzurTL edits game files, as KiboTL and other translation patches do. The game uses an anti-cheat system; this is your call.
- KiboTL's English isn't copied into this repository. AzurTL downloads it from KiboTL's own repository.
- This repository holds the releases only: `AzurTL.exe` and the shared translations.
- Settings, backups and logs live in `%LOCALAPPDATA%\AzurTL`. To undo the patch, repair the game in the official launcher.

## Commands

| Command | What it does |
| --- | --- |
| `AzurTL.exe` | Setup, then patch |
| `AzurTL.exe play` | Patch if needed, start the game, wait until it closes |
| `AzurTL.exe patch` | Patch if needed |
| `AzurTL.exe dry-run` | Count what would be translated, without changing anything |
