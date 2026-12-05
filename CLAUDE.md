# Flak & Fury — notes for Claude

Side-scrolling WWII dogfighter for the browser. Read [ROADMAP.md](ROADMAP.md) for the design, what's
done and what's next; [TUNING.md](TUNING.md) for every data value.

## Working with the owner

- **Long runs in a visible window:** anything expected to take more than a minute or two (arena and band
  checks, tuner, retrain, duels at many seeds) runs in its own cmd window, started outside the app like the
  night runs (`Invoke-CimMethod Win32_Process Create` with `cmd.exe /s /k "title ... & node tools\..."`), so the
  owner can watch progress and stop it by closing the window. The tool prints progress lines and writes its
  results to a file in `notes/`, every line starting with the clock time (`[HH:MM:SS]`) (as `tools/band-check.mjs` does). At most 8 threads. Claude watches that file
  for the end line, and for the window going away (closed or crashed), with a background `until` loop. Short
  runs (`node --test`, quick checks) stay hidden.
- **The game server runs only in the app's preview:** start it with `preview_start` (`game` in
  `.claude/launch.json`), never in a cmd window or from Bash/PowerShell. If it is down, start the preview again.
  (The visible-window rule above is for long tool runs, not the server.)
- **Test muted:** open the game as `http://localhost:8080/?mute` in the browser pane, never the plain
  URL — the owner hears test audio through their speakers.
- **GitHub:** the repo is `TheKeno/flak-and-fury` (private). Use the **TheKeno** account, never the
  machine's other active account. Don't run `gh auth switch`; for gh commands use
  `GH_TOKEN="$(gh auth token --user TheKeno)" gh ...`. A repo-local git credential helper already
  makes `git push` use TheKeno. Commit to `main` and push after each finished change.
- The owner discusses ideas before building; when they ask for suggestions, give them and wait.
- **Parking a task:** use `/backlog <description>` (one line in the ROADMAP.md backlog, then stop; no research or building).
- **Look: grim.** It's war: dark, muted, desaturated colours for anything visual (sprites, terrain,
  sky, effects, UI). When unsure, go darker. **Setting: 1943** for planes, tanks and weapons.
- **Historically accurate looks:** planes, tanks and vehicles are built from the real type's
  dimensions, all to one scale; the outline shape matters most (canopy, nose, fin, gear, wing shape).
  Compare against 3-view references and show the owner the outlines before animation or data work.
- **Balancing: fun first.** For gameplay numbers (damage, hp, loads, timings) the objective is fun
  gameplay; historical accuracy is secondary there. History still rules the looks.

## Project facts

The general workflow (sessions, wrap-up, size watch) comes from the private repo
`TheKeno/claude-workflow`; `/next`, `/backlog` and `/wrap-up` are copies in `.claude/` (update them
with that repo's `sync.sh`).

@~/Documents/Claude/claude-workflow/workflow.md

- Test command: `node --test tests/`
- Roadmap file: `ROADMAP.md` (data values in `TUNING.md`)
- Notes folder: `notes/`
- Areas: Sound, Planes, Gameplay, UI, Design, Milestone N
- Repo and account: `TheKeno/flak-and-fury`, TheKeno account, commit to `main`

## Running

```bash
node tools/serve.mjs 8080
```

Then open <http://localhost:8080>. The server also accepts PUT for existing `data/*.json` files (the
tuning panel's "Save to files"). The browser pane's preview tool may still point at an old temporary
copy of the project; if `curl http://127.0.0.1:8080/README.md` fails, start the `game` preview again (never a
cmd window).

## Code layout and conventions

- `src/sim/` — the simulation: pure, deterministic (use `world.rng`, never `Math.random`), no DOM or
  audio. One command per controller per tick (`p1`, `bot:<skill>`). Events in `world.events` drive
  sound and effects.
- `src/net/` — online play: the host runs the world, guests send commands and get snapshots. Snapshots
  are generic, so **new sim state goes online by itself if it follows the rules** at the top of
  `src/net/snapshot.js`: plain data only (no Maps/Sets/class instances a guest needs), an `id` from
  `world.nextId` on anything kept in a list, no object shared between two places except references
  to the data files, host-only bookkeeping added to `SKIP`. `tests/net.test.mjs` catches mistakes.
  The guest never steps the sim: its screen, HUD and sound read the patched world and the events.
- Drawing is blended between the last two ticks (`src/render/interpolate.js`; guests: between
  snapshots) for x, y, angle, rollAngle and aim of anything in a top-level world list. `main.js`
  writes the blended values before rendering and puts the true ones back after sound, so code run
  from the tick loop always sees true values. A new value that moves every tick and judders on a fast
  screen goes in `POSE` there.
- `src/sim/seats.js` holds who flies where (players replace bots; `MAX_PER_SIDE`, `MAX_PLAYERS`) and
  `src/sim/bailout.js` leaving a plane (wreck, parachute, soldier). `src/ui/setup.js` only draws the table.
- `src/sim/trains.js` — tanks by train on a map with a railway (Kursk): `world.trains`, the wagons as ground objects
  with `train` set, the bed (`bedAt`), railhead at the depot or the held middle station. Without track (countryside)
  the tanks come with the waves (`army.js`).
- `src/render/` — scenery, ground sprites and effects at `SCALE` = 2 pixels per world unit, planes at
  `PLANE_SCALE` = 4 (the buffer has `DETAIL` = 2× finer pixels; all else draws through a ×2 transform). World units are what all
  gameplay numbers use. HUD on its own 480×270 layer. Radar is a soft CRT canvas.
- `src/audio/` — Web Audio: AudioWorklet piston-engine synth, pre-rendered gun voices, spatial sound
  (pan, Doppler, speed-of-sound delay), mixer with buses and ducking.
- `src/ui/tuning.js` — live tuning panel (T); edits the loaded data objects directly.
- `sound-lab.html` + `src/ui/sound-lab.js` — the Sound Lab: audition and tune sounds, done ticks and notes, the vehicle list. Writes `data/sound.json` (vehicle → real engine → shared sound build, gun recipes, reverb and ducking; `src/audio/sound-data.js` looks it up). A new plane or tank should reuse its planned id there. The Lab tunes a running game over a BroadcastChannel (`liveUpdate` in `src/audio/soundscape.js`). The Sound Design tab is a slot view of the same data: engine clips, `startup` and `cutout` (the engine dying: plays on the sim events `engineOut`, `engineFire`, `engineSeized`; a synth pop when empty) under `recordings`, shared airframe sounds as `layers` named `slot_*`. `USED` in `src/ui/sound-lab.js` tells the owner where each sound is heard, so change it when a sound's use in `soundscape.js` changes. Recordings go through `src/audio/recordings.js`: per-sound `recordings` (synth level, groups, engine clips) and the owner's `layers`, with files in `assets/audio/`. Files are sorted by use into `assets/audio/<engines|guns|impacts|destruction|airframe|crew|ambience|voice|ui>/`; file names say what the sound is, group first, ending in a two-digit number: `hit-metal-01`, `inline-idle-02`, `collapse-bridge-01`; `inline-` and `radial-` are the shared engine sounds until an engine gets its own (`r2800-idle-01`). The Lab names an upload after its slot and files it in the folder for that kind of sound (`inbox/` if unknown), keeping the original name in the file's source field; rename a file and its paths in `data/sound.json` together. One file is never kept twice: the upload server reuses an identical existing file, and `tests/sound.test.mjs` fails on duplicate contents or a missing path. Two sounds may share a file and keep their own cuts. The Lab shows `folder/file.wav`. Respect sounds ticked done and read the owner's notes in `status` before changing sounds. Open with `?mute` when testing.
- `outline-lab.html` + `src/ui/outline-lab.js` — the Outline Lab: edit a plane's outline over a blueprint (never committed; kept in the owner's browser). Writes `data/outlines/<plane>.json` (metres: d back from the reference nose point, h up; `kit(o)` in `tools/plane-models.mjs` turns it into the shape helpers, `buildModel(name, o)` runs the plane's model function, or its `template`'s for a plane with none yet). Only the outline lives there; materials and markings stay in the model code. The lab has a Side view, a Plan view and an Underside view (the last two edit the same points; own picture and wingtip calibration each, kept in the owner's browser): the plan view edits the stations' half widths and the wing/tailplane `le`/`te` tables as [z, d] (`tools/planform.mjs` converts a formula wing, keeps tables sorted and sets `root`/`span`; the model needs `root` to bound the table, `fitPlanform` does it). `node tools/serve.mjs` also saves outline files, runs `tools/make-sprites.mjs [plane]` for the Build sprites button and lists outlines (`/api/outlines`). A new plane needs an outline file and, to build sprites, a function in `BUILDERS`. Fin edge tables must stay in height order on their own side (`splitFin`/`fitFin`). **Ground vehicles** (outline file with `vehicle: 'tank'`, e.g. `panzer4h`; side view only, h up from the ground): hull (`fuselage`), `turret`, `gun` (with `pivot` and `mantlet`), `tracks` (closed loop band) and `wheels` (circles), details as `bump`..`bump12` (`layer: 'turret'`, `z` pairs for skirts), `markings`, and one `tankcrew` dot; `tank()` in `tools/plane-models.mjs` builds them in layers and `make-sprites.mjs` writes `<id>-hull` (running-gear frames), `-turret`, `-gun`, `-commander`, `-gunner` and `<id>.json`. Status and limits: `notes/outline-lab.md`.
- `balance-lab.html` + `src/ui/balance-lab.js` — the Balance Lab: headless bot-vs-bot matches (each side locked to one plane type) in Web Workers, to find unbalanced planes by how far they push the ground-war front. `src/balance/runner.js` runs one match (pure; reads `world.events`, no sim changes), `plan.js` lists a scenario's matches and seeds, `report.js` writes the report (strength list, matchup grid, quick analysis, plain-words summary, compare two runs). `node tools/balance.mjs <scenario> [--full | --matchup a,b] [--half]` runs the same code on worker threads and gives the same numbers. Scenarios in `balance/scenarios/*.json`, runs saved in `balance/results/` (the dev server's `/api/balance` and PUT). A 20-minute match takes about 28 s per thread.
- `src/ui/options.js` — the player's options menu (title, Esc): key bindings (`ACTIONS` in
  `src/input/keyboard.js`), kept in localStorage and written over the loaded settings. On-screen key
  hints use `keyName()`, never a hard-coded key.
- `data/*.json` — planes, weapons, nations, ground objects, settings (camera, audio, servicing,
  collisions, radar, hud, rules). `maps/*.ldtk` — LDtk projects, read by `src/content/ldtk.js`; the
  owner may edit them in LDtk, so change them with care (never regenerate with `tools/make-map.mjs`). `assets/sprites/` — PNGs generated by `tools/make-sprites.mjs`; planes come from 3D models in `tools/plane-models.mjs` (side view, plus a `-frames.png` sheet and `.json` for the roll and ground animations).
- Scenery (buildings, trees, props) is drawn as palette-key grids in `tools/kursk-sprites.mjs` (`GAME_SPRITES` is what
  `tools/make-sprites.mjs` writes; the rest of that file is drafts, shown on `notes/kursk-assets-preview*.png` by
  running it). A new piece needs: its drawing (and a `-ruin`), an entry in `data/ground.json` (`decor: true`, width and
  height = sprite pixels / 2), a line in `GROUND_ENTITIES` (`src/content/ldtk.js`) and an entity in the LDtk project
  (no team field). `tests/scenery.test.mjs` checks all four. `?showcase=<x>` stands every piece in a row to look at.
- `pixel-lab.html` + `src/ui/pixel-lab.js` — the Pixel Lab (linked from the Outline Lab): a simple pixel editor for the
  scenery drawn in `tools/kursk-sprites.mjs` (buildings, wrecks, guns, the train, paratroopers). Saving writes
  `data/pixels/<name>.json` (rows of palette keys); from then on those rows are the sprite, the drawing code is only what
  "Revert to drawn" returns to, and a sprite the game uses is rebuilt at once. So before changing a drawing in the code,
  check `data/pixels/` for the owner's version and leave it. Sizes are fixed. The dev server serves it (`/api/pixels`).
- New tunable values: add to the data file, the tuning panel and TUNING.md.
- Match the surrounding style: short comments explaining *why*, 2-space indent, single quotes.
- Headless sim tests: `node --test tests/`. They import `src/sim/world.js`, build a world from the data
  files and the LDtk map, and step it.
