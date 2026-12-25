**English** | [Русский](Моды-и-сортировка)

Use the **Mods** tab to choose which mods RimWorld loads and in what order. **Available Mods** lists installed mods that are turned off. RimWorld loads **Active Mods** from top to bottom.

![The Mods tab](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/mods-en.png)

## Turn a mod on or off

1. Click **+** next to a mod or drag it to **Active Mods**. To turn it off, drag it back to **Available Mods** or use its right-click menu.
2. Drag an active mod into position, use the arrows above the list or click **Auto-Sort**.
3. Click **Save Order** to apply your changes. Until then, RimWorld uses the previous list. If you click **Play** or close the manager with unsaved changes, it will ask what to do.

### Select several mods

Hold **Ctrl** to select individual mods or **Shift** to select a range. You can also start on an unselected mod or an empty space and drag across the list. Hold **Ctrl** as you drag to add to your selection.

Drag any selected mod to move the group. Right-click the selection to activate or deactivate the whole group.

**Enable All** and **Disable All** apply to their respective lists. If you filter a list or use its search box, **Enable Shown** and **Disable Shown** apply to all matching results, including those outside the window. Core stays enabled.

## Undo a change (Ctrl+Z / Ctrl+Y)

On the **Mods** tab, click outside any text field. Press **Ctrl+Z** to undo a change and **Ctrl+Y** or **Ctrl+Shift+Z** to redo it. You can also click the undo button next to the unsaved changes indicator.

Before saving, you can undo up to 100 changes to the active list, including sorting, automatic fixes and loading a list from a modpack or saved game.

To restore an earlier saved order, click the history icon above **Active Mods**. The manager backs up `ModsConfig.xml` before each save and keeps the last 30 copies. Select a copy, click **Restore**, review the list and click **Save Order**. The same copies are in **Settings → Backups**.

![The Load order history window](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/load-history-en.png)

## Search, filters and sorting

Each list has its own search box. Both accept a mod name, a `packageId` or words from your [notes](#notes). You can also search **Available Mods** by author.

The filters above the lists apply to both lists. In a narrow window, click **Filters** to see them. The manager hides options with no matches. A number next to a menu shows how many filters you selected.

- Choose **Local** for mods in the game's `Mods` folder or **Workshop** for Steam Workshop mods. The Workshop filter excludes Core and DLC. You can select one source at a time.
- **Updates** shows mods with a newer version on the Workshop.
- **No 1.7** or **No 1.6** shows mods whose authors haven't listed your game version. These mods may still work.
- **DLC** shows mods that require a particular expansion. The manager reads the requirements from `About.xml` and marks missing expansions in red.
- **Categories** groups mods by content, such as races or buildings. Right-click a mod to change its category or switch back to automatic detection.
- **Color** shows mods with the selected colour marks.

Sorting **Available Mods** changes only how the list appears. Keep the folder order or sort by name, subscribers, Workshop update date, size or date added. The manager fetches Workshop statistics or calculates folder sizes when you first choose the corresponding option. Mods with missing data appear last.

## Colour marks

Right-click a mod and choose **Colour**, or choose **Colour of selected** for a group. A dot appears next to the mod name in either list. Choose **No colour** to remove the mark.

You can give the colours names of your own, such as "Nature" or "Vehicles". Open the **Colour** menu and choose **Name the colours…**.

For example, mark the mods in a group green, select green in the **Color** filter and click **Enable Shown**.

> Right-clicking a colour in the filter offers to delete every mod of that colour. Confirming deletes the mods themselves.

## Notes

The mod card has a field for a note: what the mod is for, or what to check after an update. The note saves itself. **Note…** in a mod's menu takes you straight to the field.

A mark appears next to the mod's name. Point at it to read the note.

## Mod details and relations

Select a mod to see its author, supported game versions, dependencies and source. You can place **Mod Details** on the right, below **Active Mods** or in a separate window. To detach the card, click the arrow icon in its corner. In its own window the card shows a large picture of the mod and follows your selection in the list. Close the window to put the card back.

Open **Why the mod is here** to see the rules that decided its place. If another mod changes the same things, the card shows which of the two overrides the other.

Both lists highlight translations, add-ons, the base mod and dependencies. You can also see which other mods require the selected mod.

| Indicator | Meaning |
|---|---|
| Up to 1.6 | The latest game version listed by the author is 1.6. |
| Update available or updated for this version | A newer version is available on the Workshop. |
| Not in Workshop | The Workshop page is unavailable. Freeze the installed version to keep a copy. |
| Frozen | The game uses a fixed version of the mod. |
| Log errors | The latest `Player.log` contains errors linked to this mod. Click the indicator to open the analyzer. |
| Translation | The Workshop has a translation in your chosen language. |

## Dependencies, incompatibilities and copies

The summary above the lists counts missing or disabled dependencies, load order problems and conflicts. Only categories with problems appear.

Click **Auto-fix** when available. It enables installed dependencies and adjusts the load order. If any problems remain, the suggestions open automatically. If there is no automatic fix, click **Details**. You can scroll through the suggestions separately from the mod lists.

| Problem | What to do |
|---|---|
| A mod loads before its dependency | Click **Move after it** to place the mod immediately after its dependency. |
| A required mod is missing | Click **Find on the Workshop** to open its page or search by name. Hover over the name to see its `packageId`. |
| Several mods are missing | Click **Download missing** to get the mods the manager can identify in the Workshop database. When the downloads finish, click **Auto-fix** again. |
| A translation requires a mod you don't use | Turn off the translation. |
| Two mods are incompatible | Choose which mod to keep and click **Turn off** for the other. Auto-fix leaves both enabled. |
| Two mods require each other | Reordering can't resolve this. Check the requirements and versions of both mods. |

**Ignore** hides the warning until the next sort or the end of the session. A new problem brings it back.

### Duplicate copies

If a mod appears in both the Workshop folder and the game's `Mods` folder, check which copy you need. If you keep both intentionally, click **Ignore** in the duplicates list. The warning returns if the mod's folders change.

To see hidden copies again, open **Settings → Versions and copies** and click **Show again** next to the hidden copy count.

## Warning about the last save

If you disable mods used by your latest save, the manager offers two options. **Turn back on** undoes the change. **Keep them off** leaves the mods disabled. Without those mods, the save may fail to load or lose items, buildings and pawns they added. The manager reads the save and shows what it would lose.

This warning doesn't appear when you load an entire modpack, a list from a save or a backup.

## Auto-Sort

**Auto-Sort** uses dependencies and `loadAfter`, `loadBefore` and `*ByVersion` rules from each mod's `About.xml`. It also checks your rules and the community database. You can update the database in [Settings](Settings).

### Own load order rules

If a translation loads before its base mod, drag it below the base mod. Right-click the translation and choose **Remember this place in the load order**.

The manager remembers the mod's position relative to its neighbours. Your rules take priority over the community database. Requirements in `About.xml` and the positions of Core and DLC come first. The manager tells you if they prevent the placement you chose.

To remove a mod's rules, choose **Forget own load order rules** in its menu. To review all your rules, open **Settings → Load order → Own load order rules**.

## Mod updates

While Steam is running, it checks your subscriptions about every 45 minutes and downloads new versions right away. The manager compares your mods with the Workshop at startup and marks the ones with a newer version. Click **Updates** to check again. To read the author's notes, right-click a mod and choose **What changed**.

For mods installed through SteamCMD, use **Update (N) — SteamCMD**. Without Steam, the manager compares file dates and labels the result as an estimate.

### Updated since the last save

If mods were updated after your last save, a line above the lists shows how many. It also tells you if the game version has changed. Click **Show**.

![The Updated since the last save window](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/updated-en.png)

Click a mod to read what its author changed. From here you can also restore an earlier version, freeze the current one or open the mod's page. If the game broke after the updates, click **Find the culprit among them**. The [broken mod search](Log-Analyzer-and-Broken-Mod-Search#find-the-broken-mod) then checks only these mods.

The cross hides the line until something else is updated. To turn the check off, open **Settings → Versions and copies**.

## Freezing and the previous version

Choose **Freeze this version** to keep using the current version during a playthrough. For Steam subscriptions, the manager copies the mod into the game's `Mods` folder. RimWorld loads that copy and you stay subscribed. **Unfreeze** switches back to the Workshop version.

If an update causes problems, right-click the mod and choose **Restore a version**. The menu lists the versions you had before, with their dates and the first words of the author's notes. The one your last save was made with is marked. The manager downloads the version you pick from Steam through SteamCMD and freezes it, so new updates leave it alone. No Steam account is needed for this. If SteamCMD isn't installed yet, the manager downloads it first, about 45 MB.

The manager learns about earlier versions from Steam's log, which goes back a few weeks, and remembers them. If the menu has no such item, the earlier version is unknown.

> Before 2.2.8 the manager copied mods before an update. These copies are no longer needed and go to the Recycle Bin when the new version starts for the first time.

## Other items of the mod's menu

Right-click a mod to open its folder or Workshop page. You can also exclude it from texture optimization or allow optimization again.

To cancel a subscription and remove the local files, choose **Unsubscribe and delete**. The manager asks for confirmation before you unsubscribe, delete or reinstall a mod.
