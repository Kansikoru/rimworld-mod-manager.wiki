**English** | [Русский](Моды-и-сортировка)

The **Mods** tab is the main one. On the left are the "Available Mods" (installed but turned off), on the right the "Active Mods" (the game loads them from top to bottom).

![The Mods tab](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/mods-en.png)

## Turn a mod on or off

- The **+** button of a mod in "Available Mods", or dragging the mod to the right, turns it on.
- Dragging it back to the left, or "Deactivate" in the mod's menu, turns it off.
- Select several mods with Ctrl+click and Shift+click, or draw a frame with the mouse, as in Windows Explorer: press on a mod that isn't selected (or on empty space) and drag. With Ctrl held, the frame adds to what is already selected. The menu then offers "Activate selected (N)" and "Deactivate selected (N)".
- Dragging a selected mod moves the whole selected group. Dragging a mod that isn't selected draws the frame instead.
- Change the order in "Active Mods" by dragging, or with the "Move up" / "Move down" arrows above the list.
- "Enable All" and "Disable All" act on the whole list. With a filter or a search on, they turn into "Enable Shown" and "Disable Shown" and act only on the mods shown in the list. Core stays on.

> **Important.** The game sees nothing until you press **"Save Order"**. Unsaved changes are marked "● unsaved". If you press "Play" or close the program without saving, it asks what to do.

## Undo a change (Ctrl+Z / Ctrl+Y)

Every change of the active list — turning mods on or off, dragging, sorting, "Auto-fix", loading a modpack or a save — becomes a step, up to 100 steps.

- **Ctrl+Z** undoes the last change, **Ctrl+Y** (or Ctrl+Shift+Z) redoes it. It works on the Mods tab when the cursor is not in a text field.
- There is also an undo button next to "● unsaved".

Undo works until you save. To bring back an order saved earlier, press the history icon above the active list: the "Load order history" window keeps copies of `ModsConfig.xml` from the last 30 saves. Pick a copy and press "Restore" — the list shows up as unsaved.

![The Load order history window](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/load-history.png)

## Search, filters and sorting

- "Search mods..." and "Search active..." look up mods by name.
- The filters are in one row above the lists (in a narrow window they fold behind a "Filters" button):
  - "Local" — mods from the game's Mods folder; "Workshop" — Steam Workshop subscriptions (no Core or DLC). Only one of these two can be on at a time;
  - "Updates" — mods with a newer version in the Workshop;
  - "No 1.7" (or "No 1.6") — mods that don't declare support for the installed game version;
  - the **"DLC"** menu — "Needs Royalty", "Needs Ideology", "Needs Biotech", "Needs Anomaly", "Needs Odyssey": mods that need this DLC by their About.xml. The mod's row has a DLC badge too; it is red when the DLC isn't installed, and such a mod won't load;
  - the **"Categories"** menu — categories detected from each mod's content (races, factions, buildings, weapons, QoL and more). A mod's category can be set by hand in the "Categories" item of its menu; "Detect automatically" brings back the one the program found;
  - the **"Color"** menu — the colour marks (see below).

  A menu shows how many of its filters are on. A filter that has no mods isn't shown.
- Above "Available Mods" there is a drop-down for their order: "Folder order", "By name", "By subscribers", "By Workshop update", "By size", "By date added". Subscribers and update dates come from the Steam Workshop when first chosen, the size is counted from the folders. Mods without data go last.

## Colour marks

The mod's menu (right-click) has **"Colour"**: red, orange, yellow, green, blue, purple or "No colour". For several selected mods — "Colour of selected (N)". The colour shows as a dot before the name in both lists.

A colour in the "Color" filter menu shows the mods of that colour; together with "Enable Shown" / "Disable Shown" it turns a whole group of mods on or off at once. Right-click the colour for "Delete all mods of this colour (N)…" (asks first).

## Mod details and relations

When you select a mod, "Mod Details" show on the right (or under the active list — switch with "Move the details under the active mods list" / "On the right"): author, game versions, dependencies, where the mod is from (Steam Workshop or a local mod).

Both lists highlight related mods: "translation", "add-on", "main mod", "dependency", "needs it".

Badges in a mod's row:
- "up to 1.6" — the mod doesn't declare support for the installed game version (usually not a problem);
- "update" / "updated for this version" — the Workshop has a newer version;
- "not in Workshop" — the author removed or hid the mod; freeze its version so you don't lose it;
- "frozen" — the mod's version doesn't update;
- "errors in log" — Player.log had errors from this mod on the last run; click to open the analyzer;
- "… translation" — the Workshop has a translation into the chosen language.

## Dependencies, incompatibilities and copies

An alert shows above the lists when:
- a mod needed by another one is off or in the wrong place — "Auto-fix" turns it on and moves it. A mod that stands above a mod it needs is listed by name ("X" is above "Y" but has to load after it), and **"Move after it"** puts it right after that mod;
- a needed mod isn't installed — the alert says which mod needs which, by the name from the mod's About.xml (the packageId shows on hover). **"Find on the Workshop"** opens the needed mod's page on the Workshop tab, or searches for it by name if its page isn't known. "Download missing (N)" downloads every one the Workshop database knows (after the download "Auto-fix" turns them on). If the needed mod is only a translation's original you don't use, turn the translation off;
- two mods are incompatible — the "Turn off" button for one of the pair (auto-fix leaves incompatible mods alone).

"Ignore" hides the alert until the next sort or the end of the session; it comes back if a new problem appears.

If one mod is installed twice (say, from the Workshop and in the Mods folder), a list of copies shows up: keep one. A copy you keep on purpose can be hidden with "Ignore" — it shows again if the mod's folders change. To bring hidden ones back: Settings → "Versions and copies" → "Hidden mod copies: N" → "Show again".

## Warning about the last save

If a change turns off mods your newest save was made with, the program shows **"The last save needs these mods"**: "Turn back on" undoes the change, "Keep them off" leaves it as is. Without those mods the save may not load, or lose the items, buildings and pawns they add. The window doesn't show when a whole modpack, save or backup is loaded.

## Auto-Sort

**"Auto-Sort"** orders the active mods by:
- the mods' own About.xml — dependencies, `loadAfter` / `loadBefore`, `*ByVersion` blocks;
- the community rules database (updated in [Settings](Settings));
- your own rules.

### Own load order rules

If sorting puts a mod in the wrong place (a translation before its mod, for example): put the mod where you want it in the active list and pick **"Remember this place in the load order"** in its menu. The program adds a rule "X after Y", usually one or two, and keeps it at every sort, above the rules database. A mod's own About.xml and the place of Core and the DLCs come first — if they are in the way, the program says the mod "can't stay here".

To remove a mod's rules — "Forget own load order rules (N)" in its menu. All rules are in Settings → "Load order", the "Own load order rules" card.

## Mod updates

The **"Updates"** button compares installed mods with the Steam Workshop and marks the ones with a newer version. Steam downloads the updates itself when Steam or the game restarts. If mods are downloaded with SteamCMD, an "Update (N) — SteamCMD" button appears. Without Steam, file dates are compared and the result is marked as an estimate.

"What changed" in the mod's menu shows the author's notes on the latest updates.

## Freezing and the previous version

- **"Freeze this version"** keeps the installed version even when the author publishes an update. A mod from a Steam subscription is copied into the game's Mods folder — the game loads the copy and the subscription stays. "Unfreeze" brings back the Workshop version.
- **"Restore previous version (from date)"** — when "Updates" finds a newer version, the program copies the installed one beforehand (one copy per mod). If the update broke the game, this item in the mod's menu brings the old version back and freezes the mod. An update Steam downloaded before the check can't be saved any more. Turned on and cleaned up in Settings → "Versions and copies", the "Previous mod versions" card.

## Other items of the mod's menu

- "Open mod folder", "Open in the Workshop tab".
- "Move to Recycle Bin", "Unsubscribe", "Unsubscribe and delete", "Reinstall" — these ask first; files go to the Windows Recycle Bin.
- "Exclude from texture optimization" / "Allow texture optimization".
