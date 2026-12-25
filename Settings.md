**English** | [Русский](Настройки)

Click the gear at the bottom of the sidebar. Choose a section on the left or press **Ctrl+K** and type its name. For example, search for **Folders and files** to change the game path.

![The Settings tab](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/settings-en.png)

## Appearance

- "Language" — English, Russian or Chinese.
- "Theme" — a card per theme with a small preview. The window's title bar takes the theme's colours too.
- "Accent:" — the colour of buttons, selected items and links. The first dot is the theme's own colour, "Custom" is any colour you like. If it is too dark or too light, the program adjusts it a little so that text stays readable.
- "Program icon" — for the logo, the window and the taskbar button: match the theme, classic, or custom colours for the planet, the gear and the background. The program file and its shortcuts keep the usual icon.
- "Seasonal look" — snow in winter, a garland around New Year, petals in spring, fireflies in summer, leaves in autumn. Turn it on or off here.
- "Interface font" and "Text size:" — if text looks blurry, try another font or a larger size.

Everything applies immediately.

![The RimWorld theme](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/theme-rimworld-en.png)

## Tabs

A switch per tab: Mods, Workshop, Modpacks, Saves, Translations, Optimizer, Log Analyzer. A tab turned off leaves the side bar (its features stay where a button leads to them). Settings can't be hidden: tabs come back from here.

On the first start only **Mods** and **Workshop** are on — turn on the others when you need them.

"Names in the side bar" — off: icons only, the name shows on hover. A narrow window always shows icons only.

The program window shrinks down to 640×480: the side bar and buttons turn into icons, and columns stack. You can also [detach a tab into its own window](Home#separate-windows).

## Folders and files

- "RimWorld Game Path", "Workshop Mods Path", "ModsConfig.xml Path" — "Browse..." to pick by hand.
- "Detect paths automatically" — look them up again.
- "Check Steam API" — whether the link to the Steam client works (it's needed for subscriptions).

Under the game path you see which game version was found ("Detected: RimWorld … | engine …"). If `ModsConfig.xml` isn't in the usual folder, "Play" starts the game with `-savedatafolder` so it reads the same config. If you start the game yourself, add this option to the shortcut.

## Game launch

- "Launch Parameters" — options for the installed game version and "Extra arguments:".
- "Back up latest save file before launching the game" and "Keep backups per save:".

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

### Hidden warnings

Pairs of mods you pressed "Don't show again" for. The manager doesn't warn about their order. You can bring back one pair or all of them.

## Versions and copies

### Mod updates

"Watch for mod updates" (on by default). At startup the program compares your mods with the Workshop, and the Mods tab shows which of them were updated [since the last save](Mods-and-Sorting#updated-since-the-last-save).

### Hidden mod copies

"Show again" — bring back to the list of copies the ones you hid with "Ignore".

## Backups

The copies the program makes by itself, with their date and time: load orders, saved games, the mods' settings, the app's settings and original textures. "Restore" brings a copy back.

- A load order opens on the Mods tab; the game sees it after "Save Order".
- A saved game comes back as a separate file with the date in its name, and your current one stays unchanged.
- Restore the mods' settings while the game is closed. The current ones are kept as a new backup.

## App

- "Tell me when a new version is out" — at startup, at most once an hour, the program asks GitHub for the latest release. "Check now" asks right away, "GitHub page" opens it in the browser.
- "App folder" — where the settings, backups and the cache are. Click to open it.
- **"Settings in a file"** — see below.
- **"Feedback"** — "Report a bug" and "Suggest an idea". The form on GitHub needs a GitHub account; the program's and the game's versions are filled in.
- **"Game"** — the found RimWorld version, its engine and folder. Click the card to open the game folder.

### Updating the program

When a new version is out, a badge "v… is out" appears under "Play". Click it to read what is new, then press "Update". The program downloads the new version from GitHub, checks it against the published checksum and restarts. If the load order isn't saved, save it first.

The version before is kept. To go back to it, press "Bring it back" in this section. If a new version closes right after it starts, the one before returns by itself.

The Windows program and the AppImage update this way, starting with 2.2.8. The `.tar.gz` archive, the macOS app and a program in a folder it can't write to are updated by hand: the window opens the version's page.

### Bug report

"Report a bug" puts everything needed to find the cause into one file: the versions and settings, the mod list, `About.xml` of the enabled mods, the game's logs and the program's crash log. Untick what you don't want to share and press "Save the report…". Then open the form on GitHub and drag the file into it.

Your account name in paths and your Steam ID are taken out of the files. The program sends the report nowhere by itself.

### Settings in a file

All of the program's settings in one zip file — for a backup or for moving to another computer.

- **Save to file…** creates a ZIP with paths, launch options, layout, sorting rules and the rules database. It includes mod colours, notes and categories, modpack tags and images, per-pack mod settings, hidden duplicates and optimizer exclusions. Cache files, logs and `ModsConfig.xml` backups stay outside the archive.
- **"Load from file…"** — replaces the current settings with the file's. The current ones are kept first in `settings_before_import.zip` in the program's folder, and "Backups" brings them back.
- After loading, the program offers "Restart" (or "Later"): the new settings apply after the restart, and until then the program won't write over them. If the load order isn't saved, save it or undo the changes first.
- Paths that don't exist on the new computer are skipped — set them again in "Folders and files".

## The program's folder

The manager stores settings, backups, cache files and `crash_log.txt` in the following locations by default. `previous_version` holds the version before the last update.

- Windows — `%LOCALAPPDATA%\RimWorldModManager`
- Linux — `~/.local/share/RimWorldModManager` (`$XDG_DATA_HOME/RimWorldModManager` if set)
- macOS — `~/Library/Application Support/RimWorldModManager`
