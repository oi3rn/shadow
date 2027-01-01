# Shadow changelog

## 1.0.2 (beta) — 2027-01-01
New:
- Black-item event: sometimes an item disappears from your inventory and
  reappears blackened near a dark place. Bring light to take it back; it
  is never permanently lost.
- Auto-update from a fixed GitHub manifest (asks first, verifies the
  download, installs on close/reopen).
- Mobs get proper cast shadows too, soft and transparent, capped for
  performance. Rarely, one mob's shadow is wrong.
- Village billboard easter egg advertising Parasite Laboratory by oi3rn.
- Rare villager lines about how much better the world is without
  parasites (and what became of the scientist).
- Something new is watching.

Fixed from Davi's 1.0.1 test:
- Cast shadow is now a whole player-shaped silhouette draped over the
  ground and bending up walls, anchored at the feet — no more disjoint
  dark rectangles, no plank through the body at night, no floating
  shadow at your feet while flying (it projects far below and fades).
- All shadows are more transparent.
- /animtest: your real hands rise first and stay visible; shadow hands
  crawl in slower and smaller, in a clear sequence.
- Shadow imitates with a delay from stage 1, growing with stage.
- R key emotes fixed; emote poses no longer break the player model.
- No more chat messages announcing that the shadow copies you.
- The shadow does much more on its own now: whispers, wall climbing,
  reaching, splitting, staring, swapping at high stage.

Verified: builds on Minecraft 26.4.1 + Fabric; dedicated server loads;
commands registered; updater logic tests pass.
Needs Davi's graphical test: silhouette look on ground/walls, mob
shadows, /animtest choreography, emotes + R key, black item, billboard,
villager lines, update prompt.

## 1.0.1 (beta) — 2027-01-01
- Real 3D first-person arms with your own skin (no flat Paint hands),
  ground/wall cast shadow, emotes + R key, Shadow creative tab.
- Davi: animation "ficou tão bom", but shadow looked like disjoint
  rectangles / a plank, R key did not work, emote broke the model.

## 1.0.0 — 2026-12-31
- First build: shadow entity, first-person scare, Bright Lantern.
- Davi: flat Paint-like hands, shadow felt like a pet.
