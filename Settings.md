# Settings

**English** | [Русский](Настройки)

The **Settings** tab (gear icon). Everything you change is kept between runs.

## Language and look

- "Language" — English, Russian or Chinese.
- "Interface font" and "Text size:" — if text looks blurry, try another font or a larger size. Applies immediately.
- "Tell me when a new version is out" — once a day the program asks GitHub for the latest release and shows a badge next to the version. It never downloads anything by itself.

## Tabs

The "Tabs" card: untick "Workshop", "Modpacks", "Saves", "Translations" or "Optimizer" to remove the tab from the top bar (its features stay where a button leads to them). Mods and Settings can't be hidden.

"Log Analyzer in the bar:" — the full name, "Log" or "Icon". "Settings as a gear icon only" shortens the Settings tab.

The program window shrinks down to 640×480: tabs and buttons turn into icons, and columns stack.

## Paths Configuration

- "RimWorld Game Path", "Workshop Mods Path", "ModsConfig.xml Path" — "Browse..." to pick by hand.
- "Detect paths automatically" — look them up again.
- "Check Steam API" — whether the link to the Steam client works (it's needed for subscriptions).

Below the paths you see which game version was found ("Detected: RimWorld … | engine …"). If `ModsConfig.xml` isn't in the usual folder, "Play" starts the game with `-savedatafolder` so it reads the same config. If you start the game yourself, add this option to the shortcut.

## Launch Parameters

- Options for the installed game version and "Extra arguments:".
- "Back up latest save file before launching the game" and "Keep backups per save:".
- "Launch RimWorld".

## SteamCMD and Workshop

- The "SteamCMD — mods without the Steam client" card — see [Workshop and SteamCMD](Workshop-and-SteamCMD#steamcmd--mods-without-the-steam-client).
- "Workshop: search through the Steam client when the site refuses" — a fallback for the Workshop tab.

## Companion mod

The "Companion mod: exact loading time" card — install, update and remove, see [Companion Mod](Companion-Mod).

## Community Rules Database

The load order and compatibility rules "Auto-Sort" uses. You see how many rules the database has.
- "Update from the internet" — download the latest database from GitHub (CC0 license).
- "Import from file" — take the database from a `communityRules.json` file.

## Previous mod versions

- "Save a mod's version before it updates" (on by default). When "Updates" finds a newer Workshop version, the program copies the installed one — one copy per mod. If the update broke the game, the mod's menu has "Restore previous version".
- "Saved versions: N (size)", "Folder", "Delete all".

## Settings in a file

All of the program's settings in one zip file — for a backup or for moving to another computer.

- **"Save to file…"** — the archive gets the paths and launch options, the program's layout, own load order rules, mod colours, modpack tags and pictures, modpack mod settings, own categories, hidden mod copies, the optimizer's exclusion list and the rules database. Caches, logs, previous mod versions and `ModsConfig.xml` backups are not included.
- **"Load from file…"** — replaces the current settings with the file's. The current ones are kept first in `settings_before_import.zip` in the program's folder, so you can bring them back with the same "Load from file…".
- After loading, the program offers "Restart" (or "Later"): the new settings apply after the restart, and until then the program won't write over them. If the load order isn't saved, save it or undo the changes first.
- Paths that don't exist on the new computer are skipped — set them again in "Paths Configuration".

## Hidden mod copies

"Hidden mod copies: N" → "Show again" — bring back to the list of copies the ones you hid with "Ignore".

## Own load order rules

At the very bottom. The "X after Y" rules added by "Remember this place in the load order" in an active mod's menu. "Remove the rule" for each one, and "Reset all own rules (N)", which asks first. More in [Mods and Sorting](Mods-and-Sorting#own-load-order-rules).

## The program's folder

Settings, cache, backups and `crash_log.txt` are kept in `%LOCALAPPDATA%\RimWorldModManager`.
