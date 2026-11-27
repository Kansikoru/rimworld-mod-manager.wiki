**English** | [Русский](Сохранения)

The **Saves** tab shows which mods each save was made with: what's missing, and how to enable the mods exactly as in the save.

![The Saves tab](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/saves.png)

## What a save shows

Pick a save in the list. You see:
- when it was saved, its size and game version. If the save was made in another version, the program warns you: the game may open it, but some mods may behave differently;
- "Mods in the save (N)" marked as "Enabled now", "Installed but disabled", "Not on disk", "Enabled but not in the save";
- whether the current mod list matches the save: the same mods, only a different order, or a different list.

## Enable mods as in the save

- **"Enable as in the save"** — the save's mods in its order go to the Mods tab. The game sees them after "Save Order".
- **"Save as modpack"** — make a modpack with this save's mods, to enable it from the Modpacks tab.

If some mods aren't installed, they can be downloaded just like the missing mods of a modpack: by subscribing, with SteamCMD, through the Workshop database or by name (see [Workshop and SteamCMD](Workshop-and-SteamCMD#missing-mods-without-a-link)). The game often writes mods into a save without a Workshop link — the link database finds most of them.

## Rename, delete, backups

- A save can be renamed or deleted (the `.rws` file goes to the Recycle Bin).
- "Read the saves folder again" — if saves appeared while the program was open.
- Before every game launch from the program, the latest modified save is copied into `Saves/Backups` (turned on in Settings → "Game launch", along with how many copies to keep). "Backups folder" opens it.

## Protecting the last save

If on the Mods tab you turn off mods your newest save was made with, the program asks whether you really want that — the "The last save needs these mods" window. More in [Mods and Sorting](Mods-and-Sorting#warning-about-the-last-save).
