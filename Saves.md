**English** | [Русский](Сохранения)

Use **Saves** to check which mods you need to continue a game and restore their load order. If the tab is missing from the sidebar, open **Settings → Tabs** and enable **Saves**.

![The Saves tab](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/saves.png)

## Compare mod lists

Select a save to see its date, file size and RimWorld version. If you've moved from 1.6 to 1.7, for example, check that your mods support the new game version.

**Mods in the save** shows whether the active mods and their order match the save. Use the labels to check any differences.

| Label | What to check |
|---|---|
| Enabled now | These mods are already active. Their order may differ. |
| Installed but disabled | You already have these mods. You can enable them without downloading them again. |
| Not on disk | The manager couldn't find these mods in the game or Workshop folders. |
| Enabled but not in the save | These mods are active now but weren't on the list when you saved the game. |

## Restore the load order from a save

1. Select the save and click **Enable as in the save**. The manager replaces your active list with the list from the save. The save file stays unchanged.
2. If any mods are marked **Not on disk**, subscribe to them on Steam or download them with SteamCMD. **Enable as in the save** keeps their places in the list but doesn't download their files.
3. Open **Mods** and review the list. Skip **Auto-Sort** if you want to keep the original order.
4. Click **Save Order**, then launch RimWorld and load your save.

If the save doesn't include a Workshop link, look up the mod in the Workshop database or search by name. See [Missing mods without a link](Workshop-and-SteamCMD#missing-mods-without-a-link).

To keep your current list active and use the saved game's mods later, click **Save as modpack**. You'll find the new modpack under [Modpacks](Modpacks).

## Files and backups

While the tab is open, the manager checks for new saves every 30 seconds. Click **Read the saves folder again** to refresh the list immediately. You can also rename a save or move its `.rws` file to the trash.

Open **Settings → Game launch** to enable backups and choose how many to keep. Each time you launch RimWorld from the manager, it copies **the most recently modified save**. This may be different from the one you selected.

Click **Backups folder** to open `Saves/Backups`.

## Disabling a mod used by your latest save

When you disable one of these mods on the **Mods** tab, the manager offers to turn it back on. See [Warning about the last save](Mods-and-Sorting#warning-about-the-last-save) for when the warning appears and what happens if you leave the mod disabled.
