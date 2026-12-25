**English** | [Русский](Workshop-и-SteamCMD)

## The Workshop tab

Open **Workshop** to find a mod, read its description and check its requirements. Subscribe through Steam if you use the client. To download mods without the client, see **SteamCMD** below.

![The Workshop tab](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/workshop-en.png)

- **"Mods"**: the "Search the Workshop…" field, sorting ("Popular this week", "Popular this month", "Most subscribed", "Newest", "Recently updated") and the **"Tags"** menu: the type ("Mod", "Translation", "Scenario") and the game version ("Any version" or a specific one); "Clear tags" turns them all off. Turn pages with "Back" / "Next".
- Pick a mod to see its description, subscribers, update date and dependencies: which are installed and which aren't.
- **"Download"** or **"Download with dependencies (+N)"**. Downloads go through Steam or SteamCMD, as set in Settings. Installed mods are marked "installed".
- **"Collections"**: search collections, see their mods ("N of M installed"), "Save as a modpack" (Core, your DLCs and the collection's mods, already in load order), and a button that downloads every mod of the collection you don't have yet.
- **"Downloaded"**: the collections you downloaded or added here yourself. The sidebar shows their number next to Workshop.

Every mod's menu on the Mods tab has "Open in the Workshop tab".

### If the Workshop won't open

Sometimes the Steam site answers with a server error. The program asks again by itself; if that doesn't help — "Try again" or "Open in the browser".

If Steam requires age verification, sign in to the Steam client with a verified account. Open **Settings → Steam and SteamCMD** and enable **Workshop: search through the Steam client when the site refuses**. Your profile may briefly show “Playing RimWorld” during a search.

## SteamCMD — mods without the Steam client

SteamCMD is Valve's Workshop download tool. RimWorld allows anonymous mod downloads, so no account or Steam client is needed. It's for copies of the game without Steam (GOG, for example).

- Turned on in Settings → "Steam and SteamCMD", the "SteamCMD — mods without the Steam client" card: "Download mods with SteamCMD instead of subscribing in Steam". If the Steam client isn't found, mods are downloaded with SteamCMD anyway.
- SteamCMD installs itself with the first mod download (about 45 MB), or with "Install SteamCMD".
- Mods are kept in the SteamCMD folder, and the game's Mods folder gets a link to each. "Other folder…" changes where they are kept.
- Every "Subscribe" and "Download" button in the program then downloads with SteamCMD. The download window shows each mod's state ("waiting", "downloading", "in Mods", "not downloaded") and the "SteamCMD log"; "Retry the failed ones (N)" tries again. Common reasons for a failure: the author removed or hid the mod, or a big mod timed out.
- "Last download" opens the window of the last download again.
- "Console" — your own SteamCMD commands, e.g. `workshop_download_item 294100 818773962`. They run after an anonymous login; signing in with an account isn't supported here.
- Updates of mods downloaded with SteamCMD — the "Update (N) — SteamCMD" button after an "Updates" check.

## Missing mods without a link

For modpacks and saves the program looks up missing mods by Workshop ID. The game often doesn't write the ID into a save or an `.rml`, so there are two more ways:

1. **"Load the Workshop database (47 MB)"** — an open database of which mod is on which Workshop page. Downloaded once and kept on your computer; "Update Workshop database (47 MB)" refreshes it. It finds most of the mods, and "Download" on the Workshop tab gets the mods' dependencies from it.
2. **"Find by name (N)"** — searches the Workshop for each remaining mod by its name. An item is ticked by itself only if its title matches exactly and it's the only one; check the rest yourself — a similar title can be another upload or a replacement. Then "Subscribe to ticked (N)" or "Download ticked — SteamCMD (N)".
