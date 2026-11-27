**English** | [Русский](Оптимизатор-текстур)

The **Optimizer** tab converts mod textures from PNG/JPG to DDS — a ready compressed format the game loads without decoding. Big modpacks start faster and need less video memory. Works for RimWorld 1.6 and 1.7.

![The Optimizer tab](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/optimizer.png)

## How it works

- BC7 for textures with transparency, BC1 for the rest, with mipmaps, no stretching.
- Textures with sides not a multiple of 4, or under 64 px, stay PNG. DDS files the mod's author shipped are never touched.
- On 1.6 textures are stored the same way up as the PNG, on 1.7 flipped — the way 1.7 reads them.
- Every created DDS is recorded, so a rollback removes all of them.
- After a mod update, stale DDS files are re-encoded automatically.
- On 1.6, the pawn, apparel and interface folders are left alone.

> **RimWorld 1.7** compresses mod textures to BC7 by itself and caches them (`TextureCache`). Conversion is optional on 1.7.

## Running it

1. "Scope": "All Mods", "Active Only" or "Selected Only".
2. "Max size": "No limit", 2048, 1024 or 512. Larger textures are downscaled preserving the aspect ratio. Each halving of the sides saves 4x video memory — the main cure for crashes from running out of video memory.
3. Optionally:
   - "Force re-encode existing DDS";
   - "Move source PNG/JPG to backup" — sources go to `%LOCALAPPDATA%\RimWorldModManager\texture_backup` and come back with a rollback. Leave it off if you have enough disk space: some mods read PNG files directly;
   - "CPU Threads" — how many threads to use.
4. "Scan" shows how many textures will be converted and how much video memory that saves. **"Start Optimization"** runs the conversion, "Stop" interrupts it.

A mod can be left out: in its menu on the Mods tab — "Exclude from texture optimization".

## Rollback

- **"Rollback (.dds)"** — remove every DDS the program created and bring the sources back from the backup.
- **"Roll back the selected mod"** — only for the mod selected on the Mods tab.

If DDS files not in the program's log are found (made by an older optimizer version or by the mod's author), the program asks: "Keep them" or "Delete them too". Better keep the author's DDS.

## Flip textures

If you converted textures for one game version and play another, they show upside down in the game. The program notices and offers **"Flip textures"**: every texture is compared with its source, and only the ones stored the wrong way up are re-encoded.

## The game's texture cache

"Reset game texture cache" — `TextureCache` and `ShaderCache` go to the Recycle Bin, and the game rebuilds them on start. Helps with broken or stale textures. Reset the cache after flipping or rolling back.

## Video memory check before playing

Before "Play" the program estimates how much video memory the textures of active mods will take. If they fill almost all of the graphics card's memory, you see "Warning: High Video Memory" with the "Heaviest mods:" list and the "Optimize textures" and "Launch anyway" buttons. With the [companion mod](Companion-Mod) on 1.6, a measurement from the last run replaces the estimate.
