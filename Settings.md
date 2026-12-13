**English** | [Русский](Настройки)

Click the gear at the bottom of the sidebar. Choose a section on the left or press **Ctrl+K** and type its name. For example, search for **Folders and files** to change the game path.

![The Settings tab](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/settings.png)

## Appearance

- "Language" — English, Russian or Chinese.
- "Theme" — a card per theme with a small preview, and "Accent:" — the colour of buttons, selected items and links (the first dot is the theme's own colour). The window's title bar takes the theme's colours too. Applies immediately.
- "Interface font" and "Text size:" — if text looks blurry, try another font or a larger size. Applies immediately.

![The RimWorld theme with the yellow accent](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/theme-rimworld-en.png)

## Tabs

A switch per tab: Mods, Workshop, Modpacks, Saves, Translations, Optimizer, Log Analyzer. A tab turned off leaves the side bar (its features stay where a button leads to them). Settings can't be hidden: tabs come back from here.

On the first start only **Mods** and **Workshop** are on — turn on the others when you need them.

"Names in the side bar" — off: icons only, the name shows on hover. A narrow window always shows icons only.

The program window shrinks down to 640×480: the side bar and buttons turn into icons, and columns stack.

## Folders and files

- "RimWorld Game Path", "Workshop Mods Path", "ModsConfig.xml Path" — "Browse..." to pick by hand.
- "Detect paths automatically" — look them up again.
- "Check Steam API" — whether the link to the Steam client works (it's needed for subscriptions).

Under the game path you see which game version was found ("Detected: RimWorld … | engine …"). If `ModsConfig.xml` isn't in the usual folder, "Play" starts the game with `-savedatafolder` so it reads the same config. If you start the game yourself, add this option to the shortcut.

## Game launch

- "Launch Parameters" — options for the installed game version and "Extra arguments:".
- "Back up latest save file before launching the game" and "Keep backups per save:".
- "Launch RimWorld".

## Steam and SteamCMD

- The "SteamCMD — mods without the Steam client" card — see [Workshop and SteamCMD](Workshop-and-SteamCMD#steamcmd--mods-without-the-steam-client).
- "Workshop: search through the Steam client when the site refuses" — a fallback for the Workshop tab.

## Companion mod

Install, update and remove the companion mod, see [Companion Mod](Companion-Mod).

## Load order

### Community Rules Database

The load order and compatibility rules "Auto-Sort" uses. You see how many rules the database has.
- "Update from the internet" — download the latest database from GitHub (CC0 license).
- "Import from file" — take the database from a `communityRules.json` file.

### Own load order rules

The "X after Y" rules added by "Remember this place in the load order" in an active mod's menu. "Remove the rule" for each one, and "Reset all own rules (N)", which asks first. More in [Mods and Sorting](Mods-and-Sorting#own-load-order-rules).

## Versions and copies

### Previous mod versions

- "Save a mod's version before it updates" (on by default). When "Updates" finds a newer Workshop version, the program copies the installed one — one copy per mod. If the update broke the game, the mod's menu has "Restore previous version".
- "Saved versions: N (size)", "Folder", "Delete all".

### Hidden mod copies

"Hidden mod copies: N" → "Show again" — bring back to the list of copies the ones you hid with "Ignore".

## App

- "Tell me when a new version is out" — once a day the program asks GitHub for the latest release and shows a badge next to the version. It never downloads anything by itself.
- **"Settings in a file"** — see below.
- **"Feedback"** — "Report a bug" and "Suggest an idea" open a form on GitHub with the program's and the game's versions filled in. You need a GitHub account.
- **"Game"** — the found RimWorld version, its engine and folder. Click the card to open the game folder.

### Settings in a file

All of the program's settings in one zip file — for a backup or for moving to another computer.

- **Save to file…** creates a ZIP with paths, launch options, layout, sorting rules and the rules database. It includes mod colours and categories, modpack tags and images, per-pack mod settings, hidden duplicates and optimizer exclusions. Cache files, logs, older mod versions and `ModsConfig.xml` backups stay outside the archive.
- **"Load from file…"** — replaces the current settings with the file's. The current ones are kept first in `settings_before_import.zip` in the program's folder, so you can bring them back with the same "Load from file…".
- After loading, the program offers "Restart" (or "Later"): the new settings apply after the restart, and until then the program won't write over them. If the load order isn't saved, save it or undo the changes first.
- Paths that don't exist on the new computer are skipped — set them again in "Folders and files".

## The program's folder

The manager stores settings, backups, cache files and `crash_log.txt` in the following locations by default.

- Windows — `%LOCALAPPDATA%\RimWorldModManager`
- Linux — `~/.local/share/RimWorldModManager` (`$XDG_DATA_HOME/RimWorldModManager` if set)
- macOS — `~/Library/Application Support/RimWorldModManager`
