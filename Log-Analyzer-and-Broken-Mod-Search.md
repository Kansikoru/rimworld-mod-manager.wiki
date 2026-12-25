**English** | [Русский](Анализатор-логов-и-поиск-сломанного-мода)

## Log Analyzer

If RimWorld crashes or reports errors, open **Log Analyzer**. It reads `Player.log` from RimWorld 1.6 or 1.7 and highlights mods associated with errors. Check the error details before deciding which mod caused the crash.

![The Log Analyzer tab](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/log-analyzer-en.png)

The tab is split into sections, listed on the left: "Errors", "Full log", "What changed", "What overrides what", "Find the broken mod", "Load time", "In-game load".

- **"Analyze"** (on the left) — read the latest log. If the log isn't in the usual folder — "Select log file manually".
- **"Errors"** — the summary on top: the log is clean, or how many problem mods were found. Below it are the culprit mods with the cause, an explanation and a stack excerpt. The number next to the section shows how many there are.
- **"Full log"** — the whole log with search and a filter: "All", "Errors", "Warnings", "Info".
- **"Copy for AI"** — a ready question for an AI assistant: what happened, which mods are suspects, the last lines of the log.
- **"Save report"** — as text (`.txt`) or HTML.

Common cases are explained in plain words:
- **Graphics card reset (887a0005)** — the graphics driver was reset while loading a texture, usually from running out of video memory. The series of `failed to create 2D texture` errors after it is a consequence, not the cause. Smaller textures help — the "Go to Optimizer" button.
- **Out of memory** — tips for freeing system memory.
- Defs errors, references to things that don't exist, broken textures, Harmony conflicts, missing dependencies.

On the Mods tab, a mod with errors in the latest log gets an "errors in log" badge.

### What changed since the last working run

After a successful run the manager records the mod list and file dates. Click **Save as working run** to capture a snapshot manually.

If crashes start, open **What changed** to check for removed mods, updates and changes in load order. Choose **Find the culprit among updated and added mods** to test only new or updated mods.

### What overrides what

This section shows which enabled mods change the same things and whose version ends up in the game. Sometimes that is on purpose, as with compatibility patches. If you want the other version, change the load order.

### Loading time

The "Load time" section. Every launch of the game from the program is timed and kept in the "Launch history" — e.g. loading got 40 s longer "after adding X".

- The [companion mod](Companion-Mod) gives the exact time. Without it the program estimates the time from the game's behaviour: loading is over when the game window answers again and for 10 seconds the game neither works the CPU, nor reads the disk, nor takes memory, nor writes the log.
- **"Which mods load the longest"** — loading split by mod (files, code, defs). The game writes this only with "Verbose logging"; "Launch the game with timing" turns it on for one launch and off again once the game closes. Wait for the main menu and close the game — the result shows up here.
- **"Mods' load in the game"** (the "In-game load" section, needs the companion mod) — how much of each game tick the mods' own code takes. Press "Measure on the next launch", load a save and play two minutes at normal speed; the result shows up after the game is closed.

## Find the broken mod

For when the log doesn't point at the culprit. The program turns off half of the mods at a time; you start the game and say whether the problem is still there. In a few launches this finds the mod that causes it, or two mods that only break together. About 8 launches for 200 mods.

1. Save the load order and close RimWorld.
2. In the analyzer, in the "Find the broken mod" section, press **"Find the culprit"**.
3. In "Never turn off", Core, DLC, Harmony and frameworks are already ticked. Tick other mods you trust too — the search gets faster. Press "Start the search".
4. At every step — "Enable these mods and start the game" (or "Enable only" to start the game yourself). Mods that the enabled ones need are turned on along with them.
5. Check in the game and answer "Yes, still there" or "No, all works". If the game crashes or doesn't start, that's a "Yes" too. When the game closes, the program checks Player.log and answers by itself if the result is clear.
6. Made a mistake — "Step back". Changed your mind — "Stop and restore all".

Before the start, the current mod list is saved as the "Before the search" modpack. At the end — "Turn it off, restore the other mods" (the culprit is turned off together with the mods that need it) or "Restore everything".

If the problem is there even with the "Never turn off" mods only, one of them or the game itself causes it: search again with some of those mods unticked.
