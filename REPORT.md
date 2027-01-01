# Shadow — project report

Anti-lose-the-project safeguard: this file records the complete state of
the Shadow mod so the project can always be resumed from the report
alone. Keep it updated every version. Copies live in: the project folder,
the Gmail delivery zip, and the GitHub repo (published on release).

## Identity
- Mod name: **Shadow** (exactly). Creator: **oi3rn**. Language: English.
- Author/owner: Davi (oi3rn). Built with Guide.
- Repo: https://github.com/oi3rn/shadow
- Releases: https://github.com/oi3rn/shadow/releases
- Fixed update manifest:
  https://raw.githubusercontent.com/oi3rn/shadow/main/shadow-update-manifest.json
- Status: **beta**. Current version: **1.0.2** (2027-01-01).
- Target: Minecraft 26.4.1, Fabric Loader 0.20.1,
  Fabric API 0.170.1+26.4.1, Java 25, Prism Launcher, weak PC friendly
  (lightweight, no shaders).

## What the mod is
Your own cast shadow escaped. Vanilla only has a blob shadow; Shadow
adds a real player-shaped cast shadow anchored at the feet, projected
from the sun by day and light at night, draped over terrain and bending
up walls, soft/transparent. Mobs get cast shadows too (capped). The
player's shadow is wrong: delayed mimicry (walk/sneak/emotes), wrong
head, reaching for feet, splitting arms, wall climbing, whispers,
rare rise-stare, swap-place at stage 4+, item stealing into darkness,
and one surprise event (see private note in handoff; public docs only
say "something new is watching"). Stages 1-5 grow over nights.
Counterplay: Bright Lantern / `/light` forces calm correct shadow.

## Features by version
- 1.0.0 (2026-12-31): shadow entity, first-person scare, Bright Lantern,
  root commands. Davi: flat Paint hands, pet-like shadow.
- 1.0.1 (2027-01-01): real 3D first-person arms (own skin), ground/wall
  shadow, emotes wave/dance/clap/point/bow/scare + R key, Shadow creative
  tab + spawn egg. Davi: animation very good; shadow disjoint rectangles
  / plank through body / floating while flying; R key broken; emote
  broke player model; no imitation delay at start; /animtest shadow
  hands too fast/big; shadow too passive; chat spam about copying.
- 1.0.2 (2027-01-01): draped silhouette renderer (terrain + walls,
  feet-anchored, transparent, flying projection/fade), mob cast shadows,
  /animtest choreography redo, delay from stage 1, R key fix, emote pose
  fix, no copying chat, black-item stealing event, auto-update, village
  billboard easter egg (Parasite Laboratory by oi3rn), rare villager
  reference lines, surprise watcher event, REPORT/CHANGELOG safeguards.

## Commands (root only, no prefix)
- `/animtest`, `/shadow`, `/shadow stage <1-5>`, `/light`,
  `/emote wave|dance|clap|point|bow|scare`, R key cycles emotes.

## Code map (project: ~/workspace/minecraft-sombra-mod/)
- `src/main/java/dev/oi3rn/shadow/ShadowMod.java` — registration,
  commands, villager lines, billboard hook, light flash.
- `ShadowEntity.java` — shadow brain: projection, delayed mimic buffer,
  events, item theft, watcher, stages.
- `StolenItemEntity.java` — blackened stolen item, light recovery,
  auto-return, never lost.
- `Billboard.java` — village-edge billboard placement/build.
- `ShadowData.java` — saved data: stage/nights/banish + billboard spots.
- `Emotes.java`, `AnimPayload.java`, `BrightLanternItem.java`.
- Client: `ShadowClient.java` (R key, renderers, mob shadows, updater),
  `ShadowSilhouette.java` (draped cast-shadow quads),
  `ShadowRenderer.java`, `ShadowModel.java`, `FirstPersonAnim.java`
  (real-hand scene + captions), `EmoteAnim.java`, `MobShadows.java`,
  `BlackItemRenderer.java`, mixins (hands, player model, blob shadow),
  `client/update/UpdateLogic.java` (pure logic, unit tested),
  `client/update/ShadowUpdater.java` (manifest check/prompt/download/swap).
- Tests: `src/test/java/.../UpdateLogicTest.java` (plain main, all pass).
- Docs: README.md, CHANGELOG.md, REGRESSION.md, REPORT.md (this file).

## Build
```
source .local-env.sh   # JDK 25 + Gradle home + proxy/truststore setup
~/workspace/tools/gradle-9.9.4/bin/gradle build --offline --no-daemon
# jar: build/libs/shadow-<version>.jar
```
Server smoke: `gradle runServer --offline --no-daemon`, then console:
`help emote`, `summon shadow:shadow`, `stop`.
Logic tests: compile test classes, run
`java -cp build/classes/java/test:build/classes/java/client dev.oi3rn.shadow.client.update.UpdateLogicTest`.

## Test status 1.0.2
- Gradle build: SUCCESS (Java 25, MC 26.4.1, Loader 0.20.1,
  Fabric API 0.170.1+26.4.1).
- Dedicated server: loads ("Shadow loaded. Watch your feet."), world
  Done, `/emote` literals listed, shadow + black_item summon, clean stop.
- Updater logic tests: 17/17 pass (version compare, manifest parse,
  SHA-256, staged swap, other mods untouched).
- Graphical client: NOT opened in the build environment. All visuals
  (silhouette drape, wall bending, mob shadows, /animtest, emotes/R,
  black item, billboard, villager captions, update prompt) need Davi's
  in-game test. Do not claim visuals work until he confirms.

## Delivery
- Jar + Gmail zip (jar renamed .jar.txt inside zip + README + CHANGELOG
  + REPORT) delivered in chat and by Gmail after Davi confirms the exact
  email text.
- GitHub release `v<version>` on oi3rn/shadow + manifest updated on main
  (manifest sha256 must match the released jar exactly).
- Auto-update only works from a version that already contains the
  updater (1.0.2+); 1.0.1 users install 1.0.2 manually once.

## Known limitations / risks
- Silhouette drape samples terrain client-side; steep cliffs/ceilings
  may clip slightly. Wall bend uses center-line profile.
- Mob shadows use sun/moon direction (not per-mob torch light).
- Billboard placement is heuristic (village edge, open flat ground);
  may occasionally fail to find a spot and retry later.
- Villager lines are captions, not speech bubbles above heads.
- Update prompt appears on a screen after launch check; download needs
  internet; swap needs close/reopen.

## What remains / next ideas (only if Davi asks)
- Davi's 1.0.2 graphical test results -> fix batch.
- Possibly: black footprints, name whisper, fake player, light flicker
  (options offered, not chosen yet).
- Leave beta when Davi says so.
