**English** | [Русский](Сборки)

Keep a separate modpack for each colony to switch between load orders without rearranging mods by hand. Each modpack stores a list of mods in load order. RimWorld reads these lists from `ModLists`, so they also appear in the game’s mod menu.

![The Modpacks tab](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/modpacks-en.png)

## Make a modpack

On the **Modpacks** tab:
- "New from current" — a modpack from the current list of active mods;
- the folder icon above the list, "Import…" — from an `.rml` file, someone's `ModsConfig.xml` or a ZIP pack (`.rml` + mod settings);
- the Steam icon next to it, "Collection…" — from a Steam Workshop collection link or a text with mod links;
- on the [Workshop](Workshop-and-SteamCMD) tab, in "Collections" — "Save as a modpack";
- on the [Saves](Saves) tab — "Save as modpack" from a save's mods.

## Enable a modpack

The modpacks are listed on the left; pick one to see its mods and actions. The search field and the tags above the list help find it. In a wide window the modpack's mods show in a column on the right, with their icons and badges.
- **"Enable"** — load the modpack and save it for the game right away.
- **"Enable and play"** — the same, then start the game.
- "Open in Mods" — load the modpack on the Mods tab without saving, to adjust it first.
- The other actions are in the **"More"** menu: "Save current order here", "Duplicate", "Rename", "Compare", "Merge with…", "Export…", "To a Steam collection…", "Copy as list", "Delete", "Delete with its mods…".

A green dot in the list marks the modpack that is enabled now, and a red number shows how many of its mods aren't on disk. "Details" show the game version, the number of mods, how many are "Not on disk", and how it differs "Vs. the game now".

## Change, copy, delete

- "Save current order here" — write the current list of active mods into the modpack.
- "Duplicate", "Rename", "Delete" (the modpack goes to the Recycle Bin; the mods themselves don't change).
- "Delete with its mods…" — also delete the mods no other modpack has. The window shows what will be deleted.
- "Tags:" — "Stable", "Test", "Performance", "Roleplay" or your own.
- "Picture…" — the modpack's own picture (PNG, JPG or GIF), "Remove picture".

## Merge and compare

- **"Merge with…"** — pick a second modpack and a new one "A + B" appears. It has the first one's mods in their order, then the mods only in the second one, without repeats, all sorted. The two original modpacks don't change.
- **"Compare"** — how the modpack differs from the current mod list, another modpack or a save: shared mods, mods only in one of them, mods at another place.

## Missing mods

If some of the modpack's mods aren't installed, you see "Mods not installed: N".
- "Subscribe to missing (N)" — Steam downloads them itself; when it's done, press "Rescan Mods" on the Mods tab.
- If mods are downloaded with SteamCMD — "Download missing — SteamCMD (N)".
- If a mod is marked “removed from the Workshop”, check whether you still have a local copy. If you don’t, remove the mod from the pack or look for a maintained version, such as a Continued edition.
- Mods without a Workshop link (local mods and DLC) have to be found by hand. "Load the Workshop database (47 MB)" and "Find by name (N)" help, see [Workshop and SteamCMD](Workshop-and-SteamCMD#missing-mods-without-a-link).

## Mod settings with the modpack

The "Mod settings" card keeps what you change in the mods' settings windows in the game:
- "Keep settings" — a copy of the mods' settings as they are now;
- enabling the modpack puts them back into the game (files that change are copied to a backup folder first); when you switch from this modpack to another, its copy is refreshed by itself;
- "Put back now", "Keep again", "Don't keep".

## Share a modpack

- "Export…" — an `.rml` file or a ZIP pack with the mod settings (`Config/Mod_*.xml`).
- "Copy as list" — the mod list with Workshop links, to paste into Discord or a forum.
- "To a Steam collection…" — put the modpack's mods into your collection, so that one link shares the modpack.

### To a Steam collection

The Steam client must be running.

1. If you don't have a RimWorld collection yet, make an empty one on Steam's page. "Make one on Steam" opens the right page.
2. Pick the collection in the window. The manager shows how many mods will be added and which ones aren't on the Workshop: local mods and DLCs can't be in a collection.
3. If you want, tick "Take out what the modpack doesn't have".
4. Press "Add mods: N". The load order is kept. To get the link, press "Copy the link".

A collection holds up to 1000 mods. If the collection is hidden, make it visible on its Steam page, or the link won't open for others.
