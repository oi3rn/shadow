# Shadow

A Minecraft Java Fabric mod by **oi3rn**. Your own shadow escaped.

Project home: https://github.com/oi3rn/shadow — releases, source and the
project report live there, so the project is never only in one place.

Vanilla Minecraft only gives you a round blob shadow. Shadow gives you a
real player-shaped cast shadow, soft and transparent, anchored at your
feet and projected onto the ground and up walls — away from the sun by
day (stretching long at sunrise and sunset) and away from torches,
lanterns, held light and the moon at night. Mobs get proper cast shadows
too. Except yours is wrong: it lags, keeps walking after you stop,
mimics your walking, sneaking and emotes with a delay, turns its head
toward you while its body faces away, reaches for your feet, climbs
walls, whispers, and sometimes your things end up blackened near dark
places. Every few nights it grows bolder (stage 1-5). Push it back with
bright light: light forces it to behave like a correct cast shadow for a
while. And something new is watching.

Villagers occasionally remark on how much better the world is without
parasites, and a billboard at the edge of some villages advertises an old
laboratory. Easter eggs only.

## Requirements

- Minecraft **26.4.1**
- Fabric Loader **0.20.1** (or newer)
- Fabric API for 26.4.1 (**0.170.1+26.4.1**)
- Java **25**

## Install

1. Install Fabric Loader for Minecraft 26.4.1 in Prism Launcher.
2. Put Fabric API (`fabric-api-0.170.1+26.4.1.jar`) in the instance `mods` folder.
3. Remove any older `shadow-*.jar` from `mods` (for example `shadow-1.0.1.jar`).
4. Put `shadow-1.0.2.jar` in the same `mods` folder.
5. Start the game.

### If you received it by Gmail

Mail filters block `.jar` files, so the email package is a zip containing
`shadow-1.0.2.jar.txt`, plus README, CHANGELOG and REPORT:

1. Extract the zip.
2. Rename `shadow-1.0.2.jar.txt` to `shadow-1.0.2.jar` (delete the `.txt`).
3. Remove the old `shadow-1.0.1.jar` from your instance `mods` folder.
4. Put the renamed file in `mods`, next to Fabric API.

## Auto-update

Shadow checks a fixed address on launch:
`https://raw.githubusercontent.com/oi3rn/shadow/main/shadow-update-manifest.json`

If a newer version exists, it asks before downloading, verifies the
file, and installs it when you close the game — just reopen Minecraft.
Settings live in `config/shadow-update.json` (`manifestUrl`, `autoCheck`).

## Commands (all root commands, no prefix)

- `/animtest` — play the full first-person animation: your real 3D arms
  (your own skin, both hands) rise first, trembling and clearly visible,
  then long 3D shadow arms crawl in slowly from the corners, then retreat.
- `/emote <wave|dance|clap|point|bow|scare>` — play an emote with both
  real 3D arms in first person (and third person). Your shadow imitates
  it a moment later, stretched and wrong.
- **R key** — play the next emote (cycles wave → dance → clap → point →
  bow → scare). Rebindable in Controls as "Play Shadow emote (cycles)".
- `/shadow` — make sure your cast shadow is present.
- `/shadow stage <1-5>` — set how grown/bold your shadow is.
- `/light` — flash bright light: forces your shadow to behave for a while.

## Creative tab

The creative inventory has its own **Shadow** tab in the tab bar (Bright
Lantern icon), grouping the Bright Lantern and the Shadow Spawn Egg
(creative only, no recipe).

## Bright Lantern

Craftable counterplay item, also in the Shadow creative tab:

```
I G I
G L G
I G I
```
I = iron ingot, G = glowstone dust, L = lantern.

Right-click to flash strong light and force your shadow to behave like a
normal cast shadow for a while. It has 64 uses and a short cooldown.
Holding light at night also changes where your shadow falls — and light
is how you take back things the shadow hid in the dark.

## Notes

- One cast shadow per player, day and night, plus cast shadows for mobs
  nearby. The vanilla blob shadow under you is replaced.
- It cannot hurt you. It just watches. And copies you, late.
- Light is your friend — but at night, your lantern is what casts it on
  the wall.
- Beta: visuals are still being tuned from player tests.
