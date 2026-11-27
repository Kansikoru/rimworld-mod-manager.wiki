**English** | [Русский](Сборки)

A modpack is a saved list of mods in a set order. You can have as many as you like and switch between them. They are kept in the game's `ModLists` folder, so the game's own mod menu shows them too.

![The Modpacks tab](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/modpacks.png)

## Make a modpack

On the **Modpacks** tab:
- "New from current" — a modpack from the current list of active mods;
- "Import…" — from an `.rml` file, someone's `ModsConfig.xml` or a ZIP pack (`.rml` + mod settings);
- "Collection…" — from a Steam Workshop collection link or a text with mod links;
- on the [Workshop](Workshop-and-SteamCMD) tab, in "Collections" — "Save as a modpack";
- on the [Saves](Saves) tab — "Save as modpack" from a save's mods.

## Enable a modpack

The modpacks are listed on the left; pick one to see its mods and actions. "Search modpacks…" helps find it. In a wide window the modpack's mods show in a column on the right, with their icons and badges.
- **"Enable"** — load the modpack and save it for the game right away.
- **"Enable and play"** — the same, then start the game.
- "Open in Mods" — load the modpack on the Mods tab without saving, to adjust it first.
- The other actions are in the **"More"** menu: "Save current order here", "Duplicate", "Rename", "Compare", "Merge with…", "Export…", "Copy as list", "Delete".

The enabled modpack is marked "● Enabled". "Details" show the game version, the number of mods, how many are "Not on disk", and how it differs "Vs. the game now".

## Change, copy, delete

- "Save current order here" — write the current list of active mods into the modpack.
- "Duplicate", "Rename", "Delete" (the modpack goes to the Recycle Bin; the mods themselves don't change).
- "Tags:" — "Stable", "Test", "Performance", "Roleplay" or "Own tag…".
- "Picture…" — the modpack's own picture (PNG, JPG or GIF), "Remove picture".

## Merge and compare

- **"Merge with…"** — pick a second modpack and a new one "A + B" appears. It has the first one's mods in their order, then the mods only in the second one, without repeats, all sorted. The two original modpacks don't change.
- **"Compare"** — how the modpack differs from the current mod list, another modpack or a save: shared mods, mods only in one of them, mods at another place.

## Missing mods

If some of the modpack's mods aren't installed, you see "Mods not installed: N".
- "Subscribe to missing (N)" — Steam downloads them itself; when it's done, press "Rescan Mods" on the Mods tab.
- If mods are downloaded with SteamCMD — "Download missing — SteamCMD (N)".
- A mod the author removed or hid in the Workshop is marked "removed from the Workshop", and the card says "Removed from the Workshop: N". It can't be downloaded any more: take it out of the modpack or use a replacement (another version of this mod, e.g. a "Continued" or a fork).
- Mods without a Workshop link (local mods and DLC) have to be found by hand. "Load the Workshop database (47 MB)" and "Find by name (N)" help, see [Workshop and SteamCMD](Workshop-and-SteamCMD#missing-mods-without-a-link).

## Mod settings with the modpack

The "Mod settings" card keeps what you change in the mods' settings windows in the game:
- "Keep settings" — a copy of the mods' settings as they are now;
- enabling the modpack puts them back into the game (files that change are copied to a backup folder first); when you switch from this modpack to another, its copy is refreshed by itself;
- "Put back now", "Keep again", "Don't keep".

## Share a modpack

- "Export…" — an `.rml` file or a ZIP pack with the mod settings (`Config/Mod_*.xml`).
- "Copy as list" — the mod list with Workshop links, to paste into Discord or a forum.
