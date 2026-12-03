# Flak & Fury — roadmap and design notes

A side-scrolling WWII dogfighter for the browser, an original game in the genre of the 1996 classic
*Triplane Turmoil* (itself descended from *Sopwith*). Pixel art, sound-first design, take-off and
landing from your own airfield, guns and bombs, stalls and blackouts. Built so online play can be added
later.

## Decisions

- **Kursk map: longer, spaced out, a railway, tanks by train (decided 2026-11-24, discussion "Design — map size"; build 1
  built 2026-11-24, see Done "Kursk map stretched to 10,000"; build 2 built the same day, see Done "Tanks by train"):** flying the Kursk map, the areas blend together and the map is too short (6000 wide: about 40 s end to end,
  about 15 s from an airfield to the front; ten areas touching, five landmarks within 200 of each other in the
  station town). The fix is length added as **gaps**, not bigger areas. **Build 1, the map stretch:** (1) **10,000
  wide**, Germany on the left, ceiling 1200 unchanged. Each half from the edge inward: airfield, a long open run
  (about 1800), **depot moved forward** (about 400 behind its forward position, so the trains run near the action),
  forward position, about 500 of no man's land, the middle (about today's size). The gaps are **bare steppe** (owner:
  empty is fine). (2) **Major areas** (left to right): German airfield, German depot, German forward position
  (village with the windmill, orchard Pak line), the middle, Soviet forward position (ZiS-3 balka, trenches, village
  with the church), Soviet depot, Soviet airfield. (3) **Gentle slopes everywhere** (a train must climb all of it).
  **Hill 252.2 becomes a long gentle rise with the station town on its crest in the exact centre** (it sat on the
  German side of the hill); the elevator on top is the landmark of the battle, seen from both airfields. **Balkas stay
  steep** and the track crosses each on a small bridge (a landmark per forward position; a later target). (4) Areas
  are told apart by gaps, the existing landmarks spread out one per area (windmill, church, station/elevator/water
  tower; airfield masts or hangars later) and wide ground shapes (flat airfields, a slight dip at each forward
  position, the rise in the middle); colour and texture per area is a later task of its own. (5) **One railway line
  the whole length:** whole track from each map edge through the airfield to the depot and on to the station town,
  torn up in no man's land (twisted rails, craters); scenery only in build 1 (the drafts in `tools/kursk-sprites.mjs`:
  track, poles). (6) `maps/kursk.ldtk` has never been edited in LDtk (one commit, the blockout), so it is **made once
  more** by `tools/scratch/make-kursk.mjs` with the new layout; after that the file is the owner's again, never
  regenerated. Tests pass, flown muted, then the owner flies it. **Build 2, tanks by train (after the owner has flown
  build 1):** **every tank wave arrives by train** from its own map edge (flatcars carrying the tanks, reusing the tank
  sprites; a flak wagon) and unloads down a ramp at its **depot, the railhead**, or **at the middle station while the
  station is behind its side's front** (today's front, where the tanks meet; a target of the target chain later); the
  rails from the depot to the station are repaired when a side takes it. Flatcars are hit one by one, so a good attack
  thins a wave without wiping it; the next train comes on schedule. The track cannot be cut at first (bombing the
  rails or a bridge is a later idea). Infantry still marches from the depot. The train runs on a smoothed bed; the
  wagons tilt with the ground like tanks. Announced like a director event (radio call, radar marker) once those
  exist. Wave timings and depot positions are checked after build 2, not build 1. **Order (owner, 2026-11-24):**
  (a) railway scenery sprites first (whole and torn track, a small railway bridge over a balka; looks approved by the
  owner, wired in as scenery pieces), since the map is made only once; then in parallel (b) the map stretch (layout,
  ground, placing; does not touch drawings) and (c) the train sprites (locomotive, tender, flatcar with a tank, flak
  wagon; drawings approved by the owner, not in the game until build 2; does not touch the map).
  **(a) done 2026-11-24, for the map session:** three scenery pieces (LDtk entity, ground type, sprite; all no team,
  `pad: false`, so no level pad is dug under them): **`Track`** (`track`, 48 x 3 units, 96 x 7 px) and **`TrackTorn`**
  (`trackTorn`, 48 x 9, 96 x 18): lay them **end to end, one every 48 units** (x = the middle of each length); they have
  `tilt`, so each is drawn turned to the slope between its ends and the line follows the ground (gentle slopes only).
  Bombing a whole length leaves torn track. About 170 lengths for the whole line, so check the frame rate.
  **`RailBridge`** (`railBridge`, 92 x 25 units, 184 x 50 px; wreck `rail-bridge-ruin`): a timber trestle drawn for a
  **Balka zone exactly 80 units wide** (today's `balkaDepth` 22, `balkaSide` 60, smoothing 8 x 3; change those and
  the drawing needs redrawing): put the bridge's x at the **balka's middle** (zone x + 40). The game draws it on the
  balka floor, its rails then meet the track on the rims; the track stops at the rims, with its lengths' outer ends
  at the bridge's ends (bridge x +- 46). Not a level-pad piece and not a crossing: no train runs yet. A 130-wide
  battery balka needs its own, narrower balka beside it for the line. Looks: `notes/railway-preview.png`
  (`node tools/kursk-sprites.mjs railway`). In `?showcase` the bridge stands on flat ground, its outer piles in the air.
  **(c) done 2026-11-24, for build 2:** train sprites approved by the owner (`notes/trains-preview.png`, `node
  tools/kursk-sprites.mjs trains`), drafts in `KURSK_TRAINS` (`tools/kursk-sprites.mjs`, not `GAME_SPRITES`; Pixel Lab
  group "Trains (build 2)"). **Drawn at the tanks' scale, 10 px a metre**, facing right, so a tank sprite stands on a
  flatcar pixel for pixel: draw them like the tanks (sprite px / DETAIL, times the tank's `spriteScale` 1.5, or the
  tanks won't fit their flatcars). The bottom row is the wheels' lowest pixel: the rail head is just under it (the
  track's rail top is 2.5 units above the ground line, its bottom two scenery rows sunk in). Every buffer's middle is
  1.06 m up, so pieces couple end to end at their widths. Sprites (w x h px): German `loco-br52` 136x45,
  `tender-br52` 94x39, `flatcar-germany` 130x17, `flakwagen-germany` 100x34 + `flakvierling-barrels` 34x9;
  Soviet `loco-er` 117x51, `tender-er` 89x39, `flatcar-ussr` 140x17, `flakwagen-ussr` 92x32 +
  `maxim-quad-barrels` 20x11. **`TRAINS_META`** beside them gives each piece's axles' x, the two **supports** to
  tilt on (bogie centres, or the outer axles of a rigid wheelbase), the buffer row, a flatcar's **load** (the tank's
  middle x and the deck row its tracks stand on) and a flak wagon's **gun** (barrel sprite, its pivot, where it sits).
  Make a Soviet train by mirroring (it comes from the right). Still to do in build 2: wrecks of each piece, smoke and
  steam, the wheels' turning (the drivers are drawn still), the gun crews' sizes checked beside the infantry. The Er's
  length and height are estimates (no reliable source found); the BR 52 is from its published figures.

- **Cloud layer look: heaped banks (decided 2026-11-18, discussion; built the same day, see Done "Cloud layer look"; the ends were changed then):** the owner disliked the bank ends
  (a see-through fading curtain) and the four flat stripes that copy the outline. Chosen look, from the mock-ups
  `notes/cloud-edge-mockups.png` (top right), `notes/cloud-body-mockups.png` (top right) and
  `notes/cloud-top-mockups.png` (**top right, "calmer light"**), painted by `notes/cloud-mockups.mjs`
  (`heaps(true, false, 5, 'lobes', { rim: 0.45, crown: 0.75 })`):
  - **Ends:** a bank closes up instead of fading: its height shrinks to nothing and it ends in a few small heaps.
    (The loose puffs past the end barely showed in the mock-up; try them, drop them if they look like noise.)
  - **Top:** round heaps of mixed sizes from noise, not the two sine waves. Light comes mostly from height in the
    cloud, with only a weak highlight per heap, so the heaps run together instead of looking like separate balls.
  - **Body:** heaps all the way down: rows of large dim heaps inside the bank, darker lower down. **Belly:** rounded
    bulges, shaded underneath, not a ruler line.
  - **Pixels:** five muted tones blended with a 4×4 Bayer dither; no smooth gradients, no 3-pixel columns.
  - **Hiding follows the drawing:** `layerAt` in `src/sim/clouds.js` closes the same way at the ends, so a plane hides
    where you see cloud. Cover, drift and the hiding rules don't change. The veil over the planes stays.
  - Still painted once into the chunk cache (it must stay cheap). The frayed edges (bottom row of the top mock-ups)
    were left out "for now"; revisit after seeing it in the game.

- **Pull fights up: flak and high bombers closed (decided 2026-11-17, discussion; nothing to build):** the backlog item
  "Pull fights up" is mostly built: heavy flak (`flak`, from 400 up, fix builds on a plane flying straight), light flak
  (`lightFlak`, `maxAltitude`), AI bomber raids and the cloud layer (Done, milestone 8 step 3 and "Cloud layer").
  Measured with all of them: fighters still fall 72% low, 26% mid, 3% high (`notes/height-count-2026-11-17.txt`); a
  "don't follow down" bot rule was tried and dropped. So: (1) **no flak retune** until the owner has test-flown step 3;
  flak numbers are a feel call; (2) **the next lever is the events:** transports mid and ground attackers low, in the
  directors of milestone 8 (see "Direction: the front"); (3) **flak placement** is the owner's edit in LDtk, one area
  of each kind on today's map to try; (4) **arena flak for the tuner** only if the next tuner run needs it.

- **Clouds: one layer you can hide in (decided 2026-11-17, discussion; built the same day, see Done "Cloud layer"):** clouds affect play, not only the look.
  - **Where:** one broken layer across the whole map between the mid and high bands (about 750 to 850), with gaps that
    drift slowly sideways. No lone clouds at other heights for now (they can come later if the layer feels good).
  - **Hiding is one-way (owner):** a plane inside the cloud is hidden from eyes, bots' and players' alike, fading out as
    it enters; from inside it sees out as normal. A perch for the high planes to wait in and dive from, and an
    interesting mechanic. Your own plane and instruments stay fully visible.
  - **What reveals a plane in cloud:** firing (tracers show anywhere, and the plane shows for a moment, then fades back);
    radar (it shows as the radar outline once per sweep while the enemy's radar stands; with that radar destroyed it is
    truly gone); burning or smoking; crossing a gap; and **being very close: the other plane fades in fast and fully, a
    surprise** (owner; the distance is a tunable value). No engine-sound detection, no time limit in cloud.
  - **Flak:** light flak (to 350) never reaches the layer. **Heavy flak never stops firing because of cloud (owner):** it
    fires at whatever it could fire at without cloud. Cloud only slows how fast its fix builds (about half speed; full
    speed over a gap), and a working radar on the gun's side cancels that. So bombing the enemy's radar makes their guns
    worse through cloud.
  - **How much cloud:** varies per match, from broken (about 40% cover) to heavy (about 80%), never clear and never a solid
    lid; the same sky for both sides, decided by the host online. Not changing during a match (later, with weather).
  - **Bots:** all obey the same sight rules (a target that enters cloud is lost unless revealed; they search where it was
    last seen). **First only the high planes (Bf 109, P-47) use it on purpose:** with no target they climb to the layer,
    wait in it and dive on what passes below, leaving after a while to hunt if nothing comes. Every bot escaping into
    cloud when hurt or chased comes later, once the layer is seen not to make fights fall apart.
  - **How we will know:** the height count (`tools/height-count.mjs`): today fighters fall 72% low, 26% mid, 3% high.
  - **Left out:** icing, turbulence, lightning (sudden odd events). **Watch:** it must be cheap to draw (low frame rates).
  - Sim rules as always: deterministic, plain data for the snapshots; new values in the data file, the tuning panel and
    TUNING.md. This takes over the backlog line "Clouds" and the "cloud layers to hide in" part of "Weather" in Ideas
    agreed for later.

- **Main fighters tuned per band, with per-band stats (decided 2026-11-15, discussion; follows "Balance by height
  band" below and replaces its band list):** only the six **main fighters** (one per nation) are tuned until the
  owner says otherwise; the Ki-43 (replaced by the Zero) and the P-38J (heavy fighter) stay in the game but out
  of fighter tuning. **Bands, two each:** **low** B-239, La-5FN; **mid** Spitfire LF Mk IX, A6M5 Zero; **high**
  Bf 109 G-6, P-47D (the DB 605 was rated well above the Spitfire LF's Merlin 66). **Targets, each measured in
  its band:** a home plane wins against every visitor (at least 55% exchange share), equals its band-mate (50 ±3),
  and nobody falls under about 35% anywhere; visitors among themselves are free. **Tested per band** with
  `airOffset` (the thin air reads every height that much higher, so a fight that falls still flies in its band):
  low +0, mid +300, high +700, started at 300. **The order:**
  1. **Measure the six as they are, per band** (no plane changed): how far each is from its target.
  2. **Per-band stats, two only:** each main fighter gets an engine power and a turn rate value at 300, 600 and
     1000, blended smoothly between (flat outside). One peak per plane (it rises to its best band and falls after;
     the Bf 109 poor low, better mid, best high), at most about ±25% from its base. Toughness, guns and ammunition
     never change with height. Thin air stays as shared physics under it. The player must see it: the HUD
     altimeter mark shows the plane's best band. It must feel gradual (no step at a band edge).
  3. **Rough the shapes in by hand**, the owner test-flies them for feel, **then the tuner** balances one band at a
     time to the targets (night runs; 36 values).
  4. **Make the bands happen in play** (now part of milestone 8, "Direction: the front", 2026-11-16; backlog "Pull fights up"): flak low, high bombers, and a
     second measure, kills and deaths by height in the real arena. Then retry a simple "don't follow down" rule
     for the high planes, which per-band stats should finally make pay.
     **Tried and dropped (owner, 2026-11-17):** the tactic `followDown` 300 for the Bf 109 and P-47 made both worse in every
     band (band check: Bf 109 42 / 51 / 61% -> 35 / 42 / 50%, P-47 34 / 44 / 58% -> 25 / 34 / 47%; real matches 45 -> 40% and
     32 -> 23%; `notes/band-check-2026-11-17.txt`, `notes/height-count-2026-11-17.txt`). It stays off (`followDown` 2000, the
     default). **Fights are forced into the bands by events and flak, not by bot rules.** Measured with raids and both kinds
     of flak in: fighters still fall 72% low, 26% mid, 3% high, so the events to come (transports mid, ground attack low)
     and flak placement have that work to do.
  **Stage 1 measured (2026-11-15, `tools/band-check.mjs --bands low,mid,high --seeds 101-160`, 45 min,
  `notes/band-check-2026-11-15.txt`):** **mid on target** (Spitfire and Zero 55-60% against every visitor, 50/51
  between them). **Low:** B-239 and La-5FN even (53/48) and beat the high planes (61-69%), but lose narrowly to
  the mid planes there (46-48%, need 55%); the P-47 falls to 31% low (floor 35%). **High:** the P-47 on target
  (55-65%); the **Bf 109 short** (46-53% against visitors, 42% against the P-47). So stage 2's shapes: the low
  planes stronger low (or the mid planes weaker low), the Bf 109 stronger high (or the P-47 a little weaker
  high), the P-47 a little less hopeless low.
  **Stage 2 built (2026-11-15):** `bands` per plane (`src/sim/air.js` `bandAt`, `flight.bandHeights` 300/600/1000;
  the test fights happen at real y 100-450, so the band test sits on these heights), HUD altimeter tick at the
  best band (amber out of it), tuning panel sliders, tests. A bot fix it turned up: a plane turning back home
  ratcheted upward instead of looping round (as patrol did until 2026-11-12); now it builds speed level.
  **First rough pass:** B-239 and La-5FN 1.08/1/0.95 power, 1.06/1/0.96 turn; Bf 109 0.95/1/1.05 and
  0.96/1/1.04, rated height 600 → 850 (DB 605A near 5.8 km against the Merlin 66 near 3). **High band on
  target** (Bf 109 56-64% against visitors, P-47 56-66%, the two 54/46); mid nearly (the Bf 109 holds the
  Spitfire and Zero to 54% and 51% there); **low barely moved** (B-239 and La-5FN 46-49% against the mid planes);
  P-47 low 30-32% (floor 35).
  **Second rough pass (same day):** Spitfire and Zero 0.95/1/1 power, 0.96/1/1 turn; Bf 109 mid 0.98. Low planes
  now even with the mid planes low (49-50%, need 55); mid short only against the Bf 109 (Spitfire 54%, Zero 50%);
  high on target; P-47 low 31-34% (floor 35). **Next:** the owner test-flies the shapes for feel, then the tuner
  (stage 3) is taught the per-band targets and levers (`bands` values, one band at a time) and closes the gaps.
  **Stage 3 built and run (2026-11-15):** `tools/tune-bands.mjs` (notes/auto-tuner.md). The first run settled in
  4 h 18 min: Zero turn low 0.92, Spitfire turn mid 1.02, P-47 turn 1.02 everywhere; low gap about 35 → 28, mid 6 → 4,
  high on target. Small steps hardly beat the noise and the low planes' own lifts did nothing: the low band needs a
  decision (bigger steps, another lever). Applied 2026-11-16 on the owner's yes, without the P-47 turn lift (it stays a poor
  turner) and with the Zero low at 0.94, not 0.92 (it still out-turns the Spitfire low).
  **Low band settled for now (owner, 2026-11-16):** balance left as it is (low planes about 50% against the mid
  planes low, P-47 31-36% low as its weakness); milestone 8 forces fights to heights and will reshape the numbers.
  Tests (`notes/band-check-2026-11-16.txt`): +15% power and turn for the low planes beats the Zero but barely
  moves the Spitfire and crushes the high planes; the Spitfire's edge is firepower (Hispano damage -25%: B-239 56%
  against it), but weaker guns plus a mid lift gained only a little (53%). Retune after milestone 8's ground war.
  **Owner test flight (2026-11-15, Bf 109 and Zero):** "really fun to play"; no change in the plane's own feel
  noticed between bands in a busy fight, and that is how it should be. So the band edges stay gradual and
  unnoticed in play; the tuner may move the `bands` values within the ±25% limit without a feel check each time.
  Why: one set of numbers can't win in one band without winning in all (a better turn helps everywhere); per-band
  stats make three separate balancings. Fought high, the P-47 already beats the Spitfire 55% (step 2 of the
  decision below), so the plane side works once the fight stays up.

- **Balance by height band (decided 2026-11-15, discussion; step 1 built and measured the same day):** forcing styles does not
  work (turning wins low, where every arena fight happens), and height bands alone keep the fights low (see
  the entry below). **Decided:** three bands, **low** (about 300: B-239, La-5FN, Ki-43), **mid** (about 600:
  Spitfire, Zero, Bf 109) and **high** (about 1000: P-38, P-47), and the fighters are balanced to be good in
  their own band: each should win in its band and may lose outside it, nobody hopeless anywhere; styles are
  the trainer's free choice again. The order: (1) **measure first**: arena matches that start the fight in
  each band (`airStart` in `src/balance/runner.js`), the matchup grid per band, no plane changed; (2) set the
  target (about 55% or more in its home band) and tune per band; (3) the game side, so every band gets real
  fights: the flak and high bombers in the backlog ("Pull fights up"). Risks noted: fights drift down, the
  mid band is crowded (Spitfire 450, Zero 550, Bf 109 600), the measure costs three arenas, and players need
  to be told their plane's band.
  **Step 1 measured (2026-11-15, `tools/band-check.mjs`, `notes/band-check-2026-11-15.txt`):** the start
  height changes almost nothing (P-47 34 / 35 / 35 / 36% from the runway / 300 / 600 / 1000, Bf 109 42-43%,
  P-38 45-47%; the grid barely moves), because **the fights fall to the ground**: started at 1000, two-thirds
  of the P-47's deaths come under 300 and only 1% above 600. The bots turn-fight and the fight spirals down
  to where turning wins. Before tuning per band, something must keep a fight in its band (a hold-height rule
  for the bots, or the game's flak and bombers); the owner's call which.
  **Hold-height rule tried (2026-11-15, not kept):** a band floor for the dive planes (0.6 x rated height:
  P-47 630, Bf 109 360, P-38 600). Under it a pass never turns into a turn fight (it runs out and climbs back),
  and in the second version an enemy under the floor is not followed down either (it waits at the floor).
  Both made things worse: the P-47 against the Spitfire from a 1000 start 22% → 13% → 10%; over the four
  turn and all-round planes P-47 kills 232 → 132 → 63 for deaths 503 → 471 → 416, Bf 109 kills 246 → 167 →
  125. The turn fighters climb up after them and still win: the gap is turning (at 1000 the Zero turns 143
  degrees a second to the P-47's 68), not where the fight happens. So bot rules can't make the band; the edge
  in a band has to come from the planes' own numbers (step 2), or from the game side. Details:
  `notes/boom-and-zoom-diagnosis.md`, "A hold-height rule". The next step is the owner's call.
  **Step 2 (2026-11-15, kept): thin air hits turning harder above the rated height** (`settings.flight`
  `turnPower` 0.375 → 0.8, new `slowPower` 1: the slow-turn bonus fades with the power lost). Turn sheet at
  1000, slow turn: Zero 143 → 95 deg/s, Ki-43 131 → 81, Spitfire 88 → 63, P-38 82 and P-47 68 unchanged; nothing
  changes at 300. In the arena it barely moves (P-47 35.5 → 37.1%, P-38 45.5 → 48.1% from a 1000 start), since
  the fights still fall low. **A fight forced high** (tools-only `airOffset`: the thin air reads every height
  that much higher, so a fight that falls still flies high), against the Spitfire on seeds 101-160: **P-47 30.8%
  → 55.0%** at about 1000 (45.7% with the old thin air), **Bf 109 35.8 → 41.6% (about 600) → 46.2% (about
  1000)**. So the plane numbers already give the P-47 its band; what is missing is fights that stay high (step
  3). The Bf 109 still loses its own band to the Spitfire LF (rated 600 against 450); a possible touch: rated
  height about 700 (DB 605 against Merlin 66). Numbers: `notes/band-check-2026-11-15.txt`.

- **Dive planes climb to their band before fighting (decided 2026-11-14, discussion; tried 2026-11-15 and not
  kept, see the result at the end):** after the
  Spitfire was toned down the Bf 109 G-6 (40% exchange share) and P-47D (32%) are still well behind, and the tuner
  cannot close it within ±15%. Likely cause: the arena starts every fight from the airfields, low, where the turn
  fighters rule by design, and both bots have `bandClimb` 0 (never climb to their engine's band: Bf 109 rated 600,
  P-47 1050); the trainer never takes it because one step doesn't beat the noise. **Decided:** like style 0.5 last week,
  **force `bandClimb` for the boom-and-zoom role** (Bf 109, P-47, P-38; a forced value in `src/sim/tactics.js` the
  trainer never touches): climb first, dive from there. Try the values 0.6 / 0.8 / 1 and keep the best by the duels
  (32 seeds, none may break) and an arena check like the Spitfire's of 2026-11-13 (exchange share on the tuner's
  fresh seeds 101-140: a short script calling `newState()` and `check()` from `src/balance/tuner.js` with
  `runPool` from `tools/balance.mjs`, about 10 min on 8 threads; the "before" is the same run with today's tactics). Watch: a climbing bot must not be easy prey on the way up (it may turn to fight
  when the enemy is close, as the rule already says). If they are still well short after this, next is option 3
  of the same talk: lean on each plane's historical strength (P-47 toughness and firepower, Bf 109 climb or the
  gondola fit). Also agreed as worth doing: check the arena measure itself (part of the battles starting at
  height, or counting survival), since the tuner aims at whatever it measures.
  **Result (2026-11-15): worse at every value, not kept** (`ROLE_FORCED.boom` stays `{ style: 0.5 }`). Arena
  exchange share on seeds 101-140 (normal) and duels on 32 seeds, today's tactics against forced `bandClimb`:

  | | Bf 109 | P-47 | Spitfire | La-5FN | A6M5 | B-239 | Duels pass |
  |---|---|---|---|---|---|---|---|
  | today (0) | 40.1% | 32.2% | 58.8% | 56.6% | 56.1% | 56.2% | 19 of 25 |
  | 0.6 | 40.6% | 25.4% | 59.9% | 57.8% | 58.0% | 58.3% | 19 (same ones) |
  | 0.8 | 39.6% | 22.6% | 60.7% | 58.3% | 59.3% | 59.5% | 17 (turn-a6m5-v-bf109, turn-b239-v-bf109 break) |
  | 1 | 37.4% | 21.8% | 61.7% | 58.5% | 60.4% | 60.2% | 15 (also low-b239-on-p38-tail, boom-p47-on-b239) |

  The P-47 loses most (the higher the climb, the worse); the Bf 109 does not move. None of the four failing
  boom duels got better. So the low start is not the main reason, or the climb itself costs more than the
  height wins. **Diagnosed the same day** (`notes/boom-and-zoom-diagnosis.md`, "Where the dive planes die in
  the arena"): they don't die on the climb (P-47 about 4% of air time climbing to the band, Bf 109 almost none);
  the climb costs the P-47 kills (134 → 89), not lives. The real finding: in the arena the boom bots
  **mostly turn-fight** (style 0.5's fallback after a pass: about 35% of air time, plus 20% close chasing;
  diving 8-10%), two-thirds of their kills and most of their deaths come from those turn fights. Next is the
  owner's call: try forcing `style` 1 (pure boom and zoom, never turns; it lost before the 2026-11-13 dive fix,
  not tried since), option 3 (historical strengths), or the arena measure check.
  **Owner's idea tested the same day: a height band for every fighter** (no forced styles; each climbs to its
  `ratedHeight` before a fight and patrols there, fights as it likes). Arena: P-47 32% → 22%, Bf 109 40% → 41%,
  the rest about the same. The fights stay low (low planes have no reason to climb), so the P-47 only loses
  time climbing; the Bf 109's band is barely above the Zero's (600 against 550). Bands need something that
  pulls fights up to them. Details: `notes/boom-and-zoom-diagnosis.md`. Code unchanged.

- **Plane roles and balancing plan (decided 2026-11-09, discussion; step 2 built 2026-11-09, see Done):** after the first bot training showed
  turn rate still decides every fight. **The rule:** a plane that does more on the ground is weaker in the air (shot down
  more often), and the two even out over a match; air-to-air need not be even, the front must. History sets each plane's
  fighting style (strengths, weaknesses, job), not its exact numbers; fun first. The order:
  1. **Role and loadout sheet (settled 2026-11-09):**
     - **Two loadouts only, no bombs or all bombs;** every other preset is cut (players too). **Air-to-air:** no bombs
       on any plane (escorts scrambled to meet a raid): the clean standard plane, base numbers, guns and full
       ammunition; plane numbers already describe this, nothing to subtract. **Ground attack:** the heaviest load:
       P-47 3×227 kg, Spitfire 227 + 2×113, Bf 109 1×250, La-5FN 2×100, Ki-43 2×100, Bf 110 2×250, P-38J 2×227,
       Pe-3 4×100, Ki-45 2×250, Blenheim and Mosquito bay and racks, Stuka Heavy. **The Stuka is ground only** (sits
       out the air pass); **the B-239 is air only** (no ground loadout). Removing guns for a lighter bomber is a maybe
       for later, not in scope.
     - **With the ground loadout (step 5), not before:** the bombs must badly hinder dogfighting: a steeper weight cost
       (today a full load costs only about 6% turn and thrust, `world.weight`) and air resistance per external bomb
       (bombs in a bay get none). **Jettison** (drop bombs unarmed) turns the plane back into its air-to-air form;
       bots with bombs avoid fights while loaded and jettison when attacked.
     - **Air-to-air roles** (shared bot tactics; planes in a role still differ by their own numbers, which the
       auto-tuner keeps: strengths stay strengths):

       | Role | Tactic | Planes |
       |---|---|---|
       | Turn fighter | Draw enemies into tight, slow circles and win on turning; never chase a diver | Ki-43-II, B-239 |
       | All-rounder | Turn when it pays, climb or roll away when not; fights at any speed | Spitfire IX, La-5FN (best low) |
       | Boom and zoom | Get height, dive, one burst, zoom back up; never stay to turn | Bf 109 G-6, P-47D, P-38J |
       | Slasher | One fast pass with heavy nose guns, extend, come back; no turning fights | Bf 110 G-2, Ki-45 KAI, Mosquito FB.VI |
       | Gunner defence | Run straight, let the rear gunner work; fire forward only at easy shots | Pe-3, Blenheim IV |

       Air strength order for the tuner's bands: the air-only B-239 highest, the other fighters high, heavy fighters
       middle, the Mosquito low. Boom and zoom and the slasher need step 3 to win; gunner defence needs a new "run"
       tactic, also step 3. Kills per life at the start (2026-11-08 quick run): Spitfire and B-239 about 0.9, La-5FN
       0.4, P-47 0.3, Bf 109 and Ki-43 about 0.2.
  2. **Loadout system:** the two loadouts above per plane (cut the other presets), bots pick by role; each plane's air
     role recorded in the data for the bots and the tuner. Built for the air-to-air loadout first.
  3. **Groundwork, all planes:** make dive-and-climb (boom and zoom) able to win: AI tactics plus broad flight-model
     rules (speed kept in a dive, zoom climb). Today a boom-and-zoom bot loses badly.
     **Goal of step 3 (owner, 2026-11-09):** broad balancing changes only, so boom and zoom is *viable* for the later tuning; not evened out. The end goal of the whole plan: a bot with no designated style, after sim training, picks the style designated for its plane (the style check in step 4). Findings: the boom-and-zoom tactic already exists (`chaseWant`, `style` 0..1) and the first training left every plane on style 0, so diagnose why it loses before changing anything.
     **Step 3 done 2026-11-10** (`notes/boom-and-zoom-diagnosis.md`): the flight model was fine (dives gain ~35% speed, the B&Z planes zoom back 94-100% of the height, turn fighters 72-84%); the trainer was stuck because style 0.5 only wins together with height, two steps it never takes at once. New `bots.boomHeight` (150) gives every dive-from-above bot that height, so one style step finds it. Same plane, style 0.5 vs 0: Bf 109 0.57 vs 0.33, P-47 0.45 vs 0.54, P-38 0.42 vs 0.62 kills per life (before: 0.0-0.07 for every B&Z setting the trainer could reach). Pure style 1 stays non-viable; turn fighters gain from diving too, so step 4's style check should count style 0.5+ as boom and zoom and the tuner must make turning pay for the Ki-43 and B-239. Bots still fly the trained style 0 tactics until the next training, so the Balance Lab numbers are unchanged.
     **Controls stiffen at high speed (owner, 2026-11-10; built same day):** each plane's `stiffSpeed`; above it the turn rate falls off, to half at 30% faster (player and bots). Light turn fighters stiffen early, the boom-and-zoom planes late, so a diver can get away from a turn fighter. In bot duels it made no clear difference yet (diving still mostly loses; the diving bot rarely gets a clean shot on its pass, a bot-aiming problem). Kept for players and as a role lever for the auto-tuner. Diving pass tuned 2026-11-10 (dive starts 350+ out, fire range x1.6, lead capped): diving no longer loses badly, mean gain about −0.03 (P-47) and 0.00 (Bf 109), Ki-43 −0.36 → −0.14; see the diagnosis note. Retrained 2026-11-10: no plane picked 0.5 (only firing range moved for Bf 109 and La-5FN); the pass gain is too small for the trainer. Next: the bot's behaviour right after the pass, or force the style in step 4.
     **Decided 2026-11-10 (owner, discussion after step 3):** boom and zoom only has to be *viable when forced*, not found by the bot trainer (the trainer's one-step search stays blind to it; retraining after the dive-pass change picked no style 0.5). So the tuner **forces style 0.5 for the boom-and-zoom planes** (Bf 109 G-6, P-47D, P-38J) and tunes their numbers around it; the style check in this step becomes "viable when forced". No sweep of extra dive settings (`diveStart`, `diveRange`, `extendTime`, `turnRange` were discussed and dropped); an after-pass extend change stays optional and small. The step 4 goals were settled in the discussion of 2026-11-11 below.
  4. **Step 4, settled 2026-11-11 (owner, discussion):** new mechanics and a bot pass come before the auto-tuner, so the
     tuner tunes the finished game and never bakes bot flaws into plane data. Why: the bots fly badly in known ways
     (weak diving pass, one tactic for all, perfect aim); a tuner fed by them would buff the plane instead of fixing the
     bot, and humans would then fly a monster. The order, each part its own session:
     - **0. Set-piece duel tool:** two bots started in the exact situation a role is about ("Ki-43 wins a slow turning
       fight", "P-47 wins diving from height", "a turn fighter that chases a diver loses"). The expected result comes
       from the plane numbers (a plain-numbers sheet per plane: turn time, climb, dive, top speed, toughness). A lasting
       test: it proves each mechanic below does what it should, and gates the tuner.
     - **1. Flight mechanics:** **thin air** (each plane a rated height from its real engine; above it power fades,
       about a third less 400 units higher; slightly less drag and grip up high); **ceiling raised from 720 to about
       1200** on all maps (blackout above stays), three bands: low 0-350 (Ki-43, B-239, La-5FN; the ground war), middle
       350-700 (Spitfire LF, Bf 109), high 700-1200 (P-47, P-38 turbochargers); measure climb time and adjust the
       ceiling so high planes don't miss the action; radar scale to fit; **a mark on the HUD altimeter at the plane's
       rated height**. **The Spitfire becomes the LF Mk IX** (Merlin 66, rated low, 1943), so it gets a real weakness
       high. **Turn bleed per plane** (speed lost in a hard turn, wing loading; one shared number today). **Negative-g
       cutout** for carburettor engines (Spitfire, Ki-43, B-239, P-47 sputter when the nose is pushed hard down;
       injected Bf 109 and La-5FN can bunt into a dive). **Emergency power per plane** (boost and heat time; shared
       today). Ends with a numbers table per plane and a test flight by the owner.
     - **2. Guns and damage:** **bullet speed, drop and spread from real muzzle velocities** (a one-off pass over
       `weapons.json`; today all but two guns sit at speed 280-305, drop 0.10-0.15): flat fast guns hit from range on a
       diving pass, slow heavy guns need a close, steady target. **Nose vs wing guns** (from the real layout) with a
       **convergence distance** for wing guns. **Ammunition per plane** (historical loads differed for the same gun;
       firing time as the firepower lever). **Engine vulnerability per plane** (about 0.7-1.3, gentle, no sudden death:
       radials low, liquid-cooled a bit higher; maybe a slow leak that settles). **Human-like bot aim error** growing
       with bullet flight time and target turning, per skill level (bots aim perfectly today, so gun differences would
       not show in bot matches). Ends with a test flight. **Dropped:** a per-plane gun damage multiplier (inconsistent
       when two planes share a gun, invisible, hides real faults; guns are balanced per weapon for all planes instead)
       and the punishing radial vs liquid-cooled rule (a radiator hit killing the engine in a minute).
     - **3. Bot-role pass:** role tactics: stay in its height band and pull the enemy into it; fly home or fight on
       when damaged (a role setting the trainer learns); go after smoking enemies; bunt to escape (injected engines
       only); fire at convergence range; climb back after a boom-and-zoom pass. Fix whatever the duels show, then
       retrain the bots. Also teach the bots the part 1 and 2 mechanics (own height band, emergency power, bunt,
       convergence range) and check the rest of bot life (cruise, patrol, return, landing, ground attack, heavies and
       bombers) under the new ceiling, at easy, normal and ace. **About 3-4 sessions (the most uncertain part):**
       3a role tactics and new mechanics in the bots, 3b duel failures and trainer traps, 3c retrain, skill levels
       and the rest of bot life, 3d fixes after the owner's test flights.
       **Changed 2026-11-11 evening (owner, after 3b):** 3c comes before any retrain (a retrain now would be stale
       once 3c changes bots and flight), and takes: (1) **two thin-air turn fixes, both mild and in the tuning
       panel** (why: the Spitfire LF wins high up on turning, not speed: up high it is slow, and slow gives the
       slow-turn bonus; turning ignores power and thin air takes only about 7% off at 900): **turning needs power**
       first (above its rated height a plane's turn rate falls partly with its power, e.g. 60% power keeps about 85%
       of the turn; nothing changes under the rated height), then **stall speed rises with height** for every plane
       (about 10-15% at the ceiling, the slow-turn band moves up with it); (2) the boom pass (fire on the pass,
       break off when the target turns into it, climb back instead of sinking); (3) **night runs launched by
       Windows, not from Claude's shell** (WMI `Win32_Process` Create or similar): both the 3a and the 3b night runs
       were killed with the Claude app's process tree (3b's after 11 minutes; the PC did not sleep); (4) the
       trainer's progress line only on a terminal (it wrote 384 KB in 11 minutes); (5) its night runs as its last
       act (retrain, 16-seed duel sweep, full Balance Lab run, about 2-2.5 h). Skill levels and the rest of bot life
       move to 3d, owner's test flights and fixes to 3e.
       **Token rules for step 3 (owner, 2026-11-11):** (1) **at most about three fix attempts per failing duel**, then
       write down what was learned and move on (force the tactic for that role, or accept it for now); (2) **role
       tactics are forced per role** (like style 0.5 for boom and zoom), the trainer only fine-tunes knobs within
       them, and every new tactic is written with knobs the trainer can search; (3) tools report counters, not
       traces (the duel tool's compact counters line, `--brief`); (4) first job of 3a: a short map of `ai.js`
       in `notes/` (which function does what, line ranges) so sessions read only what they change; (5) short fresh
       sessions, each writes what it learned to `notes/` before it ends; (6) training and duel runs in the
       background, read only the final summary; **nights are for the machine, days for Claude:** no unattended
       Claude session overnight; a daytime session ends by starting the long runs (retrain, full duel sweep at all
       skill levels, a Balance Lab run) from a terminal so they outlive it, and the next morning's session reads
       their summaries; (7) Sonnet for routine parts (3c), Opus for the debugging (3b).
     - **4. Auto-tuner (Balance Lab stage 2).** **Levers per plane** (about ±15%, strengths stay in their top ranks):
       `thrust`, `dragCoef`, `maxSpeed`, rated height, `turnRate`, `slowTurnBonus`/`slowTurnSpeed`, turn bleed,
       `stiffSpeed`, `stallSpeed`, `hp`, `toughness`, engine vulnerability, ammunition, convergence, emergency power.
       **Set from history, not tuned:** gun position, negative-g cutout, the rated height's start value, the weapons'
       ballistics. Never outlines, sprites or real dimensions. **First pass:** the six fighters plus the P-38J (its role
       needs no new tactic); slashers and gunner defence wait for their tactics. Boom-and-zoom planes fly with style
       0.5 forced. **Goal, roles counter each other with limits:** each plane's kills per life in a band relative to the
       field average (start: turn fighters and all-rounders 0.8-1.25×, the B-239 at the top; boom and zoom 0.75-1.1×;
       later heavy fighters 0.6-0.9×, Mosquito 0.5-0.7×), and the matchup grid in this shape: boom and zoom > all-rounder
       > turn fighter while the fight stays at the boom-and-zoom plane's height, turn fighter > boom and zoom once the
       fight is low; "slightly ahead" a kills-per-life ratio of 1.1-1.4, "ahead" 1.3-1.8, "even" 0.9-1.1, **no matchup
       worse than 0.55**. **Style check:** boom-and-zoom planes land in their band with style 0.5 forced; a free training
       of the turn fighters must still pick turning; all-rounders no check. **Guards:** every duel must pass before the
       tuner starts (a failed duel is a bot problem; the report names it), duels run again after tuning and a change
       that breaks one is thrown out; the report gives the owner a short test-flight list (about 5 minutes per changed
       plane) before Apply. **The run (up to 16 h, hands off, no Claude, no tokens):** started from one command
       (sturdier than a browser tab; PC kept awake), an hours setting (16 by default), stops early when settled,
       resumes after a stop. Phases: gate (duels and a baseline, about 1 h), tuning round 1 (about 7 h, more matches per
       trial than an overnight run allows), retrain the bots on the tuned planes (about 2 h), tuning round 2 (about 3 h),
       confirm (duels, a full Balance Lab run with the ground war, a check at easy and ace bot skill; about 3 h). **The
       report** in the Lab, plain words: kills per life before and after, the grid against its target shape, each
       change and why, duel results, the test-flight list, Apply and Discard. Apply keeps the old values, one click
       undoes it. Nothing is written to plane data before Apply.
       **Changed 2026-11-12 (owner, after part 3; replaces the goal, the duel guard and the run above):**
       **Balancing goals** (for all balancing, not just this part): (1) the balance is for the owner flying against
       bots and later for players online; bot-vs-bot numbers only stand in for that, and when the numbers say even
       but a plane feels hopeless to fly, the feel wins. (2) No plane is a must-pick or a never-pick: every plane can
       win a match if flown its own way; even chances overall, not every fight even. (3) Planes stay distinct (Ki-43
       light and nimble but fragile, P-47 heavy, fast and deadly in a dive): changes stay within about ±15% and
       strengths keep their top ranks. (4) **Mild counters:** a matchup may favour one plane about 60/40, never worse
       than about 70/30 (kills-per-life ratio about 1.5, at most about 2.3), so a good pilot can still win a bad
       matchup. (5) **History against fairness:** outclassed 1943 types (Ki-43, B-239) are brought up to an even
       footing in the air within the ±15% limit, so they can fight but still feel their age; other levers (more of
       them, faster respawn, a cost) only if that isn't enough. (6) Air war first (fighters, step 4), then the ground
       war with loadouts (step 5); the front decides in the end. (7) Numbers are balanced at normal bot skill, then
       checked at easy and ace; difficulty against the player is a separate knob (backlog).
       **Part 4 now:** the tuner's goal is an **even front push for every plane** (Balance Lab strength list: no plane
       outside the noise, about ±10 m), with the matchup limits of (4) as a bound; kills per life and the matchup
       grid are reported for the owner to read, not targets (the role grid shape needs bots that can keep a fight
       high and hit on a pass, which they can't yet). **The duels are a column in the report, not a gate:** most
       failures are bot problems (the boom pass), and a gate would block the tuner or freeze the bots' weaknesses
       into plane numbers; a change that breaks a passing duel is flagged and judged in the owner's test flights
       before Apply. The "every duel must pass" guard came from Claude, not the owner. **The run: about 8 h, no
       retrain** (only if the changes turn out large), then a confirm run (Balance Lab with the ground war, a check at
       easy and ace). Levers, limits, the first-pass planes, the report, the test-flight list and Apply/Discard as
       above. **Roles are identity, not targets:** the per-role kills-per-life bands and the grid shape are gone as
       goals; the roles still decide how the bots fly each plane (forced role tactics, boom style 0.5) and which
       strengths keep their top ranks (the tuner may make the P-47 faster or tougher, never a better turner than the
       Ki-43). **The style check stays as a guard:** tuned boom planes must still win by diving, and a free training
       of the turn fighters must still pick turning; a change that breaks that is thrown out.
       **Also settled 2026-11-12:** (a) **first pass: the six fighters only** (Bf 109 G-6, Spitfire LF Mk IX, P-47D,
       La-5FN, Ki-43-II, B-239), the Balance Lab's fighters scenario as it is; the P-38J waits. (b) The tuner may build
       today's bot weaknesses (the boom pass) into the numbers: accepted; the run is cheap and hands-off, so it is run
       again when the bots get much better, and the owner's test flights before Apply check the feel. (c) **The tuner
       never goes past its limits:** a plane that can't reach even within ±15% (likely the Ki-43: its weakness is
       firepower, set by history) is reported plainly, and the other levers of goal (5) are discussed then. (d) Human
       players fly differently (boom and zoom comes easier to people than to bots): nothing built now; goal (1) and
       the test flights cover it, looked at again when online play has real players.
       **Changed 2026-11-12 evening (owner): the Zero replaces the Ki-43 in the fighter roster.** Kill times showed the
       Ki-43 needs 5-10 s of fire where every other fighter needs 1-3 (14.4 damage a second, 70 hp; unchanged since it
       was added on 29 Oct): no ±15% lever closes that. The A6M Zero (1943: A6M3, A6M5 from the autumn; 2 x 20 mm +
       2 x 7.7 mm, fragile, superb turn, stiff when fast, short cannon ammo) is a true turn fighter with real teeth.
       It becomes Japan's standard fighter and takes the Ki-43's place in the fighters scenario; the Ki-43 stays in
       the game as the lighter option, out of the balance roster. **Sprites: the Ki-43's as a placeholder** (backlog)
       until a 3-view and the outline review; data, guns and sound now. **The 8 h tuner run waits** until the Zero
       is in, then: a Balance Lab check, then the run. Fires from hits for all guns: not needed for the Ki-43 any
       more; to be decided on its own merits later.
       **Changed 2026-11-12 evening (owner): balance the fighters air-to-air, not by front push.** The ground war is
       far from finished, so front push is a bad measure for now; step 4 makes fighter planes balanced and fun in
       the air. **The tuner flies the bot trainer's arena** (same map and airfields, no tanks, troops or flak; air-to-air
       loadouts), which is also much faster, so more trials fit in a run. **The measure: exchange share** per matchup:
       of all planes lost in a match between X and Y, the share that were Y's (own crashes and stalls count as losses).
       50% is even; goal (4) maps straight onto it: slightly ahead about 60/40, **never worse than 70/30**. A plane's
       strength is its mean exchange share over all its matchups; **even is about 45-55%**, and only a plane off by
       more than the noise is tuned. Unchanged: levers and ±15% limits, identity and style guards, duels as a report
       column, the easy and ace checks (in the arena too), the owner's test flights, Apply/Undo/Discard. **Front push
       moves to step 5** (the ground war with loadouts). Order: the Zero in (data and guns, Ki-43 sprites as the
       placeholder) and the tuner switched to the arena and exchange share (two sessions, different files, may run at
       once), then a quick arena check of the six fighters, then the 8 h run.
       **Changed 2026-11-12 late (owner): a fighter design pass comes before the tuner** (full record:
       `notes/fighter-design.md`). Keep history's order per attribute, choose the gaps for fun; every fighter has two
       or three real strengths and two real weaknesses (+ about 8%, ++ about 15% from the middle of the field).
       **Identities:** Zero turns (fragile, slow, poor diver); B-239 the tough turner with a solid punch (slow); Spitfire
       good at all, best at none (short ammo); La-5FN fastest low (weak high); Bf 109 G-6 climb and vertical (light
       guns, stiff); P-47D dive, firepower, toughness, high altitude (slow and poor climber low, poor turner).
       **Kill-time band:** about 2 s of solid hits in the middle, hard limits 1.0-3.5 s for any pair. **Matchup plans:**
       every pair has a winning plan for both sides, never worse than about 60/40 (15 pairs in the note).
       **Firepower:** the P-47 flies its six-gun field fit, the .50 M2 does about 15% more damage; the Spitfire comes
       down to about 62/s. **Target card** per fighter in the note: the build sets the numbers to it (plane sheet), and
       the tuner fine-tunes within ±15% around it. **No new HUD in flight:** each plane's character shows in the
       hangar when picking it (a plane card: bars for the seven attributes from the plane sheet, one line on how it
       wins, best turn speed, stall speed and where the controls stiffen, in km/h). The owner chose to build it all
       in the design session (2026-11-12): the Zero, the design numbers, the tuner switched to the arena, the hangar
       card, then an arena check and, with the owner's go, the 8 h run.
  5. **Second loadout:** go through 2-4 again with the ground war on; goal: the front even across matchups.
  This replaces the auto-tuner's goal in "Balance Lab: bot battles" stage 2 (calming the front with fighters only).

- **Bot training: bots learn how to fly each plane (decided 2026-11-08; built 2026-11-08, see Done):** the first quick
  Balance Lab run showed every bot flies every plane the same way (pure pursuit plus turn-fighting, `chaseWant` in
  `src/sim/ai.js`), so turn rate decides fights (kills per life 0.87 Spitfire/B-239 against 0.23-0.26 Ki-43/Bf 109/P-47)
  and about a quarter of all deaths are own-fault collisions and crashes. Calibrate the bots before balancing planes.
  - **Tuned settings, not a neural network:** each plane gets a few bot settings; a trainer searches for the values
    that win most. It can only choose among tactics written into the bot code, so those come first.
  - **Hands-off for the owner:** one "Train bots" button in the Balance Lab (and a CLI command), run e.g. overnight,
    ending with a short plain-words summary per plane (what it learned, kills per life before and after, own-fault
    deaths). Settings go in their own file, `data/bot-tactics.json`, applied directly with no approval step (they are
    bot behaviour, not plane data); one click restores the previous settings. Plane data is never changed by it.
  - **Choices made:** one setting set per plane (not per opponent); air-only arena, 2v2, a few minutes, no ground war
    (much faster; measure first); each plane trains against all six flying their current best settings, a few rounds;
    win measure kills per life with a penalty for crashes and collisions, every setting within limits; a change is kept
    only when better than the noise. Afterwards the trainer starts a quick Balance Lab run by itself.
  - **Settings to learn (first set):** fighting style (turn-fight to dive-and-climb boom-and-zoom), height kept over
    the enemy, lowest speed allowed in a fight, when to break off a losing fight, firing range, throttle in turns.
  - **Build order:** 1) fewer own-fault collisions and crashes (all planes); 2) the new tactics in `ai.js`, each behind
    a setting read per plane from `data/bot-tactics.json` (deterministic, tuning panel, TUNING.md); 3) the air-only
    arena, speed measured; 4) the trainer (shares the search loop with the Balance Lab's planned stage 2 auto-tuner),
    the button, the summary, the restore. The owner then test-flies against the trained bots.

- **Balance Lab: bot battles to find unbalanced planes (decided 2026-11-08; stage 1 built 2026-11-08, see Done):** a headless
  balance tool with its own page, so the owner can run hundreds of bot matches without tokens and see which planes
  differ from the rest. Replaces the backlog's "Balance simulation system".
  - **The measure is the front.** With only fighters flying, the front should not move much more than in a same-plane
    match; if it does, the matchup is unbalanced. The front = the point halfway between each side's most forward tank
    or infantry squad, sampled every 10 game-seconds. Also count how often a side reaches the enemy depot or hangar.
  - **First scenario:** the 6 fighters only (Bf 109 G-6, Spitfire Mk IX, P-47D, La-5FN, Ki-43-II, B-239). Heavy
    fighters, the Mosquito and the Stuka are meant to hit ground forces harder and are balanced later. Every pairing
    with sides swapped (cancels map bias), plus a same-plane baseline per fighter (shows the drift with no difference).
    Bots locked to one type each (no random mix, no plane switching), 4 per side, normal skill, countryside map, 20
    game-minute matches. Modes: quick (about 10 matches per setup), full (about 50), or one chosen matchup.
  - **Stats per plane type:** air kills, deaths, tank kills, other ground kills (trucks, soldiers), kills per life,
    front movement with it. The sim already credits kills (`by` on `shotDown`, `groundDestroyed`, `soldierKilled`,
    `squadWiped`). **Strength list:** each fighter's average front push over its matchups, sorted, with a flag only when
    the difference is bigger than the noise between seeds.
  - **Quick analysis per matchup (no AI):** compares the two planes on extra stats (shots, hits and hit rate, damage
    taken per life, time alive, kills from above vs level/turning, cause of death: fighter, flak, tank MG, crash or
    stall, collision; time rearming; bombs dropped, tank kills per bomb, strafing kills), names the biggest differences
    in plain words and links them to the values in `TUNING.md` to look at. Shows what differs, not proven causes. A few
    small counters may be needed in the sim (keep it deterministic; new state follows the `snapshot.js` rules).
  - **Report:** a plain-words summary on top ("explain like I'm 5", written from templates by the tool itself, saying when
    a difference is just noise), front-over-time charts (mean line plus spread band), the stats table, a matchup grid
    coloured by front push, and two runs side by side to compare before and after a tuning change. Raw results saved as
    files in the repo.
  - **Balance Lab page (`balance-lab.html`)**, like the Sound and Outline Labs, served by `tools/serve.mjs`. Matches run
    in the browser in Web Workers (the sim has no DOM). Tabs: **Run** (pick a scenario and planes, quick/full/one
    matchup, start, progress with time left, cancel, a **queue** of runs that go one after another), **Results** (past
    runs, the report), **Scenarios** (shows the scenario settings; editable bots per side, match length, map; grows
    into the setup editor). **All cores by default, a "half cores" switch** for playing during a run. The tab must stay
    open; the owner starts runs before leaving for work. Grim look like the other labs.
  - **Scenarios are JSON files**, built so later versions can add bot behaviour settings (aggression, bombing priority)
    and custom setups.
  - **Command-line version** with the same runner code (`node tools/balance.mjs <scenario>`) for runs without the browser.
  - **Stage 2, later (not in the first build):** an auto-tuner that takes the flagged planes, nudges one allowed value a
    small step, reruns their matchups and keeps changes that calm the front, within limits the owner sets (which values,
    how far). Suggestions only; nothing is written to the data files without the owner's approval in the Lab.
  - **Speed (measured):** a 5 game-minute world with ground units and no planes stepped at about 100× real time in
    Node. Guess with 8 bots: 10–20 s per 20-minute match, so a full run (36 setups × 50) takes an hour or more on all
    cores. Measure it first and fit the quick/full sizes to it.

- **Balancing aims at fun (decided 2026-11-08):** for gameplay numbers (damage, hp, loads, timings) fun comes first; historical accuracy is secondary there and still rules the looks (also in CLAUDE.md).

- **Direction: the front, first map the Kursk salient (decided 2026-11-08, discussion; not built):** resolves the
  owner's MOBA note. This is milestone 8.
  - **Fights at different heights (owner, 2026-11-16):** flak, AI bombers and paradrop planes are used to force the
    fights to happen at different heights, so each height band (low, mid, high; decision "Main fighters tuned per
    band") gets its own fights in play: e.g. flak pushing planes up or down, bombers and transports flying at set
    heights that fighters must climb or dive to. This takes over stage 4 of that decision ("Make the bands happen in
    play"). **Settled in discussion 2026-11-16 (not built):**
    - **Heights first, on today's map,** before the target chain (build order steps 2 and 3 below): playable
      without a new map, shows whether flak and bombers really pull fights apart before the directors are built
      on the idea, and gives the low band its retest.
    - **One job per band:** **low** (about 300) ground attack: dive bombers pulling out, strafers on columns and
      convoys (B-239, La-5FN); **mid** (about 600) transports on their way to the drop, which drop from mid so the
      parachutes hang longer (Spitfire, Zero); **high** (about 1000) AI bomber raids (Bf 109, P-47). Event planes
      fly straight and level at their height.
    - **Two kinds of flak (owner).** **Light** (2 cm Flak 38, Soviet 37 mm 61-K): fast tracer streams, direct hits,
      from the ground to the top of the low band (about 350), deadly to anything low over enemy ground, fighters
      too; a few guns at every target. It pushes fighters up; low over your own ground is safe. **Heavy** (8.8 cm
      Flak 36, Soviet 85 mm 52-K): slow timed bursts, from about 400 up past the high band, at the big targets
      (depot, airfield). It mainly punishes planes that fly straight and level: its bursts creep closer the longer
      a plane flies straight (gradual, never sudden) and it barely hurts a turning fighter, so it is the bombers'
      and transports' problem. Job it creates: knock out the heavy guns before your raid arrives ("safe sky where
      the enemy flak was"). Today's `flak` in `data/ground.json` (reach 700, burst every 2.6 s) becomes the heavy
      gun with new numbers; the light gun is new. All numbers here are starting points.
    - **Flak placement shapes the map (owner):** where the guns stand makes different fights over different
      areas. Positions are part of the map, placed by the owner in LDtk; each target gets its own mix (a village
      with only light guns pushes the fight to mid; a depot ringed by heavy guns cannot be crossed by bombers until
      the guns are bombed). On today's map: one area of each kind, to try it.
  - **Rules decided again (2026-11-16; handed here by "Ground rules reset"):** **no points:** the front is the
    score (targets held, the airfield falling); the HUD keeps `KILLS n  LOST n` and the after-action report says
    what decided the battle (it can feed progression later). **The runway stays untouchable.** `hangarHealth`
    stays as it is and is decided with the win rule in the final battle step.
  - **How the directors launch (2026-11-16):** **a clock sets the pace** (an event about every 90 s per director,
    the gap shrinking over the match: the escalation), **the front picks the event** (only what makes sense now: a
    paradrop on the next target, a raid on the depot while it stands, ground attackers when a column is on the
    road). No help for the losing side: both directors follow the same mirrored rules. Heights are fixed per
    event type (above). Events are announced about 20 s ahead (radio call, radar marker) so there is time to
    climb. In the heights step the director is only a seed: one bomber raid per side every few minutes.
  - **The player is air support.** Dogfighting and bombing stay the core. The AI ground war is the story, and the
    player's job is to help the troops reach their goals. Without air support the ground war roughly stalls; the planes
    (players, bot wingmen, enemy bots) tip it. The aim: a loop where the player is always active in the air and what
    they choose to focus on gives different results in the battle.
  - **The loop:** take off, read the front, pick a job, fly it, come home to rearm, repeat. Several needs come at
    once and fuel, ammunition, bombs and one plane are limited, so choosing which job is the game.
  - **One front, a chain of five targets, no river or bridge** (pacing). Taking a target moves the front and has a
    concrete effect you can see; losing it reverses that. Effects: waves start from the front, so they reach the
    next line sooner; safe sky where the enemy flak was; the enemy blind when their radar falls (built); a forward
    airfield to rearm at; smaller, slower enemy waves when their depot is hit (built).
  - **No currency, no requisition.** The plane chosen in the hangar at each respawn is the strategy: fighter to
    escort and intercept, heavy fighter against transports and bombers, dive bomber against strongpoints, tanks and
    convoys.
  - **Battle directors, one per side, react to the state of the front** and launch overlapping events: paratrooper
    drops (transports fly to the next target and drop behind it; escorting them is the player's choice, and they
    die more often where enemy fighters are up or enemy flak still stands; intercept the enemy's), a strongpoint
    (bunker, anti-tank gun) holding a column that only bombs can open, enemy ground attackers on your column, and
    reinforcement truck convoys. Bot wingmen take what the player leaves. The player needs to know what is going
    on: radio calls ("transports inbound for the village"), a thin front strip on the HUD (the targets and who
    holds them), event markers on the radar, and an after-action report saying what decided the battle.
  - **The final battle:** when the front reaches the last target, the enemy airfield, AI heavy bomber raids come
    in (escort them; the airfield's flak hurts them) and the ground troops push on. Taking the airfield with ground
    troops wins. **Whether bombers and troops work together or as alternatives is found out in testing.** Until the
    heavy bombers (milestone 13) exist, existing bombers stand in.
  - **Mirrored, and it works in multiplayer** (host-run, like everything after milestone 7). Your side can lose and
    be pushed back to a last stand at its own field. Asymmetric maps come later.
  - **Death costs time only.** **Match length: 8-10 minutes** as the first target, rebalanced in testing.
    Escalation over time (bigger waves, then bombers) so a stalemate ends; no hard time limit until it has been
    played.
  - **Stupid decisions, funny consequences:** strafe the drop zone a second late and it's your own men under the
    parachutes; fly escort too tight and collide with your own transport; shoot down an enemy transport over your
    own lines and its paratroopers land in your village; a turret tossed by your bomb lands on your own infantry.
  - **A front is a historical setting:** the front chooses the ground forces, terrain and buildings; players and bots
    fly any nation's planes. **First front: the Kursk salient, summer 1943,** Germany against the USSR: Panzer IV H
    and T-34/76 (rare heavies later: Tiger; KV-1S or SU-152), Opel Blitz and ZIS-5 trucks, Ju 52 and Li-2
    transports. Open steppe and rolling grain fields, ravines (balkas), orchards, izba villages, a collective farm,
    a railway station, trenches, anti-tank ditches; burning wheat and dust. The five targets: German airfield;
    German forward position (izba village, Pak 40 line in the orchard); the middle (railway station, collective
    farm and a hill, like Prokhorovka's Hill 252.2); Soviet forward position (trenches, anti-tank ditch, ZiS-3
    battery in a balka); Soviet airfield. Each side's depot stands behind its forward position. The map is
    redesigned for this in LDtk (never regenerated with `tools/make-map.mjs`). Fronts for later maps: Sicily 1943
    (paratroopers, an asymmetric invasion), Tunisia 1943, Karelia 1943, New Guinea.
  - **Build order:** (1) **pace of the ground forces first:** tanks sped up, infantry travel in trucks (built 2026-11-08,
    see Done "Milestone 8 step 1"); (2) **light and heavy flak on today's map** (**built 2026-11-16**, see Done "Milestone 8 step 2"; the owner's
    test flight is still open; the light gun's look is approved) (the heavy gun from today's
    `flak`, the new light gun with its outline shown to the owner before data work, one area of each kind placed,
    bots respect both); (3) **AI bomber raids and the height count on today's map** (**built 2026-11-16, measured 2026-11-17**: raids, flak reach, the height count; "don't follow down" tried and dropped; the owner's test flight is still open: see `notes/milestone8-step3.md`) (one raid per side every few
    minutes, high, on the depot or radar, whose effects are built; the Blenheim and Pe-3 stand in; radio call and
    radar marker ahead; kills and deaths by height; then rerun the band check and retry "don't follow down" for
    the high planes); (4) the target chain and its effects on the redesigned map, each target with its own flak
    mix; (5) the battle directors with paratroopers as the first full event, the front strip and radio calls
    (needs the Ju 52 and Li-2 as new planes: a Planes session, the owner supplies the 3-views); (6) the other
    events; (7) the final battle and win/lose, `hangarHealth` decided there; (8) bots playing it, then the low
    band retuned. Each step its own session. (Order changed 2026-11-16: steps 2 and 3 are new, the rest moved
    down.)
  - **Kursk map, first pass: build it and fly it (owner, 2026-11-17; discussion "Design — Kursk map and the target
    chain", topic 1 of 6; **built 2026-11-17**, see Done "Kursk map, first pass"):** the layout is judged by flying, so a playable blockout comes before the rest of
    step 4 is discussed. **Layout:** new file `maps/kursk.ldtk` (countryside stays for tests and the Balance Lab),
    about 6000 wide, ceiling 1200, Germany on the left. Left to right: German airfield (0-800, radar at the map edge),
    German depot (about 1200, in a tree belt), German forward position (1600-2200: izba village, orchard with the Pak
    line), wheat, the middle (2600-3400: station and grain elevator, Hill 252.2 as a Ridge in the exact centre,
    collective farm; railway along the ground, scenery only), sunflowers, Soviet forward position (3800-4400:
    trenches as scenery for now, anti-tank ditch, ZiS-3 battery in a balka), Soviet depot (about 4800), Soviet
    airfield (5200-6000, radar at the edge). Distances mirror around the hill; each side keeps its own look. Two more
    balkas in the open steppe (about 1000 and 5000). No river, no bridge. Sketch: sent in that session (side view).
    **The blockout build:** (a) `?map=<name>` picks the map (default countryside); (b) a new **Balka** zone: a dry
    ravine sunk below the ground with steep sides (like the river channel without water), numbers in `settings.zones`,
    tuning panel, TUNING.md, a test; (c) `maps/kursk.ldtk` made **once** by a script from this layout, with today's
    entities only: airfields (germany, ussr), radar, depot, heavy flak at each depot and airfield, light flak and
    anti-tank guns and MG nests at each forward position, infantry, the Kursk scenery; the middle starts empty of
    guns. After that the file is the owner's, edited in LDtk, never regenerated. (d) **No sim changes:** today's
    rules (waves from the depot, the front where the tanks meet). (e) Tests pass; flown muted in the browser pane
    with a screenshot. **Then** the owner flies it and the discussion goes on with topics 2-6: who draws what, the
    target chain and its effects in the sim, flak per target, what must exist before it is playable (trenches,
    bunkers, train, burning wheat), the first directors and paradrops.
  - **Kept as ideas, not planned:** a smoke marker to tell your next wave to hold or push, spotting for artillery,
    bought call-ins. The ground-rules reset entry below handed the hangar's health and the meaning of destroying
    things to this discussion: destroying things now matters through the target effects; `hangarHealth` stays as
    it is until the airfield target is built.

- **Emergency power (decided 2026-11-08, discussion; built 2026-11-08, see Done):**
  Always available, no lockout, no grace period: every second costs something at once and the cost grows the longer it is held.
  - **Gain:** about +20% engine power (climb, top speed, acceleration), engine at `maxRpm`. Toggle key `E` (or `Shift` if `E` is
    taken), rebindable through `ACTIONS`.
  - **Cost, wear:** engine wear starts at second 0, about 0.5%/s, ramping with heat to about 2%/s at 15 s (3 s burst about 2%,
    15 s hold about 20%). Wear is a **permanent engine penalty until serviced** (not plain health damage): a worn engine loses
    top-end power, so it cannot hold emergency power for as long. Servicing on the ground repairs it; enemy hits add to it; a dead
    engine means gliding.
  - **Heat:** builds while on, bleeds off after switch-off (about 10 s to cool fully). Re-triggering while hot starts at a higher
    wear rate, so spamming is a bad trade, but it can always be switched on.
  - **Visible:** dark exhaust smoke trail from the first moment, **visible to enemies** (the immediate cost); strain/supercharger
    sound layer driven by the Sound Lab `emergency` input.
  - **Bots use it too, wary:** to survive fights (escape, break off when hurt), not to win them. Short bursts, never as a
    permanent boost; they also pay wear and smoke.
  - **Values** (all data, tuning panel and `TUNING.md`): boost +20%, base wear 0.5%/s, peak wear 2%/s at 15 s, cool-down 10 s,
    bot trigger thresholds.

- **Ground vehicles in the Outline Lab: tanks and trucks (decided 2026-11-08; tanks and the Opel Blitz built):** the Outline Lab
  also edits tanks and trucks (the "later tank" in the Outline Lab entry below). Build is its own session, "Planes — tank and
  truck outlines in the Lab".
  - **Scale:** same 0.1 m pixel as the planes, all to one scale (a Panzer IV H hull is about 60 px long, far more detail than
    the hand-pixelled 44x20 tank in `tools/make-sprites.mjs`). Barrel stays a separate sprite with a pivot so it can aim.
  - **First vehicle: Panzer IV Ausf. H** (the template tank; shows the outline over its sheet before any animation or data
    work, as with planes). Then the other tanks as scaled copies: Sherman, T-34/76, Churchill, Chi-Ha, BT-42. Sheets for
    all six are already in the blueprint library (check which are real 3-views). Tanks and trucks go in the New vehicle
    picker (`PLANNED`).
  - **Scoped down (discussion, 2026-11-08): only what the player sees in the side view or the game uses.** Side view only for
    tanks and trucks: no plan or underside view (the side sprite shows width only as shading), so a vehicle's overall width is
    one number in the panel. Calibrate the side view from overall length. No separate skirt or mudguard parts (they are part of
    the hull profile).
  - **Reused from planes:** blueprint library and calibration, draggable points, Fit to drawing, bumps, mirrored pairs, crew
    dots.
  - **New tank parts:** hull (stations, sloped glacis as extra stations, skirts and mudguards inside the profile), turret as
    its own sprite (so it can be tossed when the tank is destroyed: the turret toss in the Backlog's "Tank wrecks and ways to
    die"; stations plus d, h on the hull), gun (length, radius, mantlet, pivot; separate sprite so the game can aim it;
    muzzle point where shells start), running gear (track outline plus a list of circles: sprocket, idler, road wheels,
    return rollers). **The wheels and tracks animate when the tank moves** (a `-frames.png` sheet like the plane roll
    frames).
  - **Tank crew: one person, three states** (owner, 2026-11-08). One crew dot per tank (commander and gunner are the same
    man, one hatch or MG mount position). Sprites: the hull without him, with him standing up as commander, with him
    manning the machine gun. *Commander* is shown while the tank is not in combat; as soon as combat with other tanks or
    infantry starts he goes inside. *Gunner* shows when the machine gun starts firing at planes. The machine gun never
    fires at planes while the tank is in combat with infantry or tanks (the crew will not expose themselves). Lab: one
    crew dot of a new `tankcrew` type with the commander pose, the gunner pose and the MG (mount, gun position, arc); the
    state logic belongs to the Gameplay session. Open point: whether "when the gun starts firing" can also mean the main gun
    (my reading: only the machine gun).
  - **Trucks (same part of the editor):** shared `wheels` part (circles, front and rear axle, body height above ground), cab
    (profile with windscreen, door, roof), cargo bed. First truck: Opel Blitz 3-ton (forces the new parts), then one per
    nation as scaled copies (Bedford QL, GMC CCKW, ZIS-5 or GAZ-AA, Isuzu Type 94 or Toyota GB, Finland to decide). No truck
    sheets in the library yet: the owner supplies them.
  - **Passenger dots:** crew dots get a `passenger` type (seats in the bed). The infantry session reads the seat positions
    from the outline file.
  - **Cargo cover, one setting per truck (`cover`):** `open` (side boards, passengers drawn), `tarp` (canvas over bows,
    passengers hidden, rear open) and `closed` (box body or van, solid, rear doors). Every truck type can switch between the
    three (one model, one setting; bots can mix them). Dots stay in the file whatever the cover; `cover` decides whether
    passengers are drawn. Closed and tarp trucks get an `exit` point (rear door or tailgate) where infantry dismount.
    Lab: switch cover and see the sprite change, drag the roof line, tarp bows and exit point.
  - **Tarp blown off by a nearby explosion** (owner's idea): Lab side: the tarp and bows are their own part; Build sprites
    makes the truck with and without tarp (bare bed shows passengers, bench, empty bows), 4 frames of the loose tarp in a
    `-frames.png` sheet (flat, rippled, bunched, bent; started on a random frame so they do not flap in step) and a
    crumpled landing sprite. `closed` trucks have no tarp and are not affected. Game side (truck session): a plain `tarpOn`
    flag (net snapshot rules), cleared by a blast within a radius and above a size, event `tarpBlown` for sound (canvas
    flap) and effect; the loose tarp is a short-lived scenery object (list item with an `id` from `world.nextId`, plain
    data, no collisions) thrown away from the blast, speed by distance. Cloth look, all cheap: frame flutter at an uneven
    rate, rocking tumble (about ±40° at an uneven rate, not a steady spin), strong drag so it drifts and sways down slower
    than a solid piece, lands as the crumpled sprite with a small dust puff and no bounce, fades after a few seconds.
    Optional later: stretch along the flight direction; tearing into 2 or 3 shreds. Without the tarp passengers are visible and
    exposed to blasts and strafing. New values (blast radius, size threshold, chance, drag, sway, rock angle, fade time) go in
    the data file, the tuning panel and TUNING.md.
  - **Not here:** truck and infantry logic (driving, loading, dismounting, bots) is a separate session.

- **Ground rules reset before the MOBA discussion (decided 2026-11-08, discussion; built 2026-11-08):** the owner wants
  the damage and scoring rules taken out now and decided again, in one place, in the MOBA discussion. Three
  changes, built in this order in one session (they share `ground.js`, `plane.js`, `hud.js`, `main.js`, the
  data files and the tests):
  1. **Terrain damage cap: the deepest single crater wins.** `terrain.js` keeps the map's original heights
     (never changed after load, kept out of the snapshot). A crater's bowl is `craterDepth * (1 - d^2)` below
     the original ground, and a hit sets the height to `min(current, original - bowl)`: a second bomb on the
     same spot digs nothing new, a bigger bomb deepens the hole to its own depth and no further, offset hits
     merge into a trench no deeper than the biggest bomb. Order-independent, no new tunable (a bigger bomb
     is just a bigger `craterDepth` in `weapons.json`). The thrown-up rim gets the same rule,
     `max(current, original + rim)`, applied only to columns not dug, so rims cannot stack into spikes or
     refill a pit. The floor of 4 units stays. Check every `craterDepth` in `weapons.json` (some small
     weapons may dig more than intended). Tests: repeated hits, small then large bomb, trench.
  2. **Runway untouchable; runway damage and take-off numbers removed.** A crater whose x is on a runway does
     nothing (`digCrater` shrinks to that one rule). Remove: the open/damaged/closed states, clear-stretch
     maths, crater filling and `stepRunways` (`runway.js`), the `runway` block in `settings.json`, its
     tuning-panel rows and TUNING.md entries, the runway score and the events `runwayCratered`,
     `runwayClosed`, `runwayReopened`, `runwayFilled` (messages in `main.js`, dust in `renderer.js`),
     `runwayNeeded` on all planes in `planes.json` and in the tuning panel, the "runway too short" spawn
     check (`plane.js` ~216; a plane still starts `SPAWN_INSET` into the runway), the HUD runway lines
     (`hud.js` ~164-197) and the bots' clear-stretch use (`ai.js` ~174, ~392: they use the whole runway).
     Delete `tests/runway.test.mjs`; edit the tests that use `clearRunway`/`runwayNeeded` (`bots`,
     `ground-handling`, `stations`). Drop the backlog item "Advise a plane that can take off".
     **Stays:** the hangar and ground crew (servicing, fire-fighting, bots waiting for the crew, all driven by
     `hangarHealth`) are untouched until the MOBA discussion.
  3. **Scoring removed.** Delete `plane.score` (also in `seats.js`, `bailout.js`), `award()` in `ground.js`,
     `points` in `data/ground.json` and the events, the "+N" in the destroyed messages (`main.js` ~438; the
     message itself stays), the "Points" tuning row and TUNING.md, and `SCORE` in the HUD line. **Kills and
     lost counters stay:** the HUD reads `KILLS n  LOST n`. The `score` variables in `ai.js` are target
     picking, not points: they stay. Update `ground.test.mjs` and `field.test.mjs` to check destruction only.
  Last step: re-measure the stutter over heavily bombed terrain (F3 overlay, a scripted batch of craters,
  `?skip=terraincache` for comparison); with the cap, a fully bombed area stops changing, so chunk repaints
  should stop. If it still stutters, the fix is repainting only the changed columns of a chunk and keeping
  spare rows so the canvas does not resize. Nothing in the MOBA discussion is decided by this.

- **Remove the Bf 109 F-4 completely (decided 2026-11-07, discussion; built 2026-11-07):** the G-6 already fills
  Germany's fighter slot, the F-4 is a 1941–42 type outside the 1943 setting, and its model predates
  measuring. Remove `bf109` from the game, delete the backlog item "Rebuild the Bf 109 F-4".
  - **Remove:** the `bf109` entry in `data/planes.json`, `data/outlines/bf109.json`, its sprites in
    `assets/sprites/`, its entry in `data/sound.json` (check whether the id is a shared engine reference
    first), its place in the Outline Lab lists (`src/ui/outline-lab.js` ~1893, 1905, 2010) and
    `tools/plane-models.mjs` `BUILDERS`, and mentions in TUNING.md and notes.
  - **Ju 87 template:** the Stuka is built from the F-4's model (`tmpl: 'bf109'`). Move it onto the G-6
    template (`bf109g6`) and rebuild its sprites; the Stuka must look unchanged or better. If that is
    awkward, keep the F-4 model function as an internal template only (no plane entry) and say so here.
  - **Tests:** about 20 files in `tests/` use `defId: 'bf109'` as the stand-in plane (also
    `tests/outlines.test.mjs`, `tests/bailout.test.mjs`): switch them to `bf109g6`, then `node --test tests/`.
  - Update the milestone 6 / hangar notes lines that say "the F-4 stays as a lighter option".

- **Bomb stations: hardpoints, loads and weight (decided 2026-11-06, discussion; steps 1 and 2 built 2026-11-06):** a plane's
  one bomb slot (`armament.bombs`, `bombOffset`) becomes a list of **hardpoints** plus a **load**, so the
  Stuka carries an SC 500 on the crutch and four SC 50 on wing racks, bombers get bays and mixed loads,
  and the hangar editor (milestone 9) gets slots and a weight budget.
  - **Hardpoints** in `planes.json`: `hardpoints: [{id, kind, offset, group, maxKg}]`; kinds `crutch`
    (fuselage), `rack` (wing, left and right pairs drop together) and `bay`. Offsets in the plane's own
    frame like `noseOffset`, typed by hand; **`planes.json` is the single source of truth**, and `bombOffset`
    goes away. The Outline Lab marker feature (backlog "underside point features") comes later and will
    read and write these same positions. A plane with one bomb slot gets one hardpoint at its old
    `bombOffset`, so it behaves exactly as today.
  - **Load:** a list of `{hardpoint, weapon}`; the default is `loadout` in `planes.json`, the hangar editor
    writes the same list later. In the sim `p.bombs` becomes `p.stations` (`{hp, def, loaded}`); helpers
    `bombsLeft(p)`, `bombsFull(p)`, `nextStation(p)` replace every read of `p.bombs.count` (rearm in
    `airfield.js`, HUD count, AI bomb choice and impact prediction in `ai.js`, the save/restore near
    `plane.js` line 969, the tuning panel's bomb section). The AI keeps heavy bombs for tanks, small ones
    for soldiers. Stations are plain data, so online snapshots carry them without changes
    (`tests/net.test.mjs` checks).
  - **Release:** the `bomb` key (Q) drops the next station; the bomb view is its own held key (`bombView`, right mouse), in which the guns key drops bombs instead of firing (see Done, 2026-11-08). It drops the next station in `group` order (the Stuka's
    crutch first, so the bomb clears the propeller, then the racks); a bay releases as a salvo or ripple
    (interval per hardpoint, bay doors open briefly). Holding no longer rips the whole bay; only the release counts, once.
  - **Bomb aimer:** milestone 12 makes it a seat with its own control and the bomb indicator; until then
    the pilot drops the bombs and AI fills empty seats. The system needs no change for it: `cmd.bomb` just
    comes from another seat.
  - **Choice:** both named presets per plane (2 to 4, e.g. "Stuka: heavy", "Stuka: light") and
    per-hardpoint choice in the hangar editor, limited by each hardpoint's `maxKg`.
  - **New weapon `sc_50`:** `blastRadius` 22, `blastDamage` 70, `craterRadius` 10, `craterDepth` 5,
    `drag` 0.12 (below `fab_100`; crater and drag are guesses, tunable).
  - **Weight (own stage after stations; bombs only, fuel can follow without a redesign):** every weapon
    gets a `weight` (kg, bombs first, guns and ammo later if wanted), every plane an `emptyWeight` and a
    `maxLoad`. Load fraction = bombs still carried / `maxLoad`, derived from the stations, so no snapshot
    state. One simple effect, not physics: less effective thrust (slower acceleration and climb, longer
    take-off roll), slightly higher stall and take-off speeds, slightly lower turn rate; dropping bombs
    gives it all back. A few global knobs in the tuning panel and `TUNING.md`, plus the per-plane weights.
    A plane without weight data behaves exactly as today (effect zero). Watch: `runwayNeeded` must be
    calibrated for the heaviest loadout, and the take-off, bot and landing tests and the AI (`maxSpeed`,
    turn behaviour in `ai.js`) assume today's numbers. Also feeds the hangar editor's weight budget.
  - **Build order:** (1, done 2026-11-06) station system with the Stuka (SC 500 crutch + 4 SC 50 racks, new `sc_50`) and the
    Mosquito FB.VI (bay + wing racks; currently 2 GP 250 on one offset), all other planes one hardpoint at
    their old offset, tests and TUNING.md; (2, done 2026-11-06) weight; (3) hangar loadout editor, now the Hangar entry below; (4) visible bombs on the
    racks (the backlog item "External bomb mounts and visible bombs"); (5) bays and the heavies (Blenheim,
    Ju 88, B-17F, Lancaster, He 177, Pe-8).
- **Hangar: plane, loadout and parking (decided 2026-11-06, discussion; not built):** the hangar becomes the one place
  where you choose your **plane and its bomb load**; it replaces the Esc-menu "switch plane" option (step 3 of the
  bomb stations entry above). Side switching stays in the Esc menu for now.
  - **When it opens:** on death or bail-out, and when you **land and park at your own hangar**. It never blocks:
    the respawn roll-out runs as today and opens the throttle as soon as it is done. The hangar opens on your
    **last plane and last loadout** (remembered per plane in localStorage), so a quick player never touches it.
  - **Shape:** a compact panel over the world during the roll-out (plane strip with a nation filter, presets, a
    `H` key or click to open the full page: per-hardpoint rows limited by `maxKg`, weight bar against
    `maxLoad`, the effect read from `flyingDef`). Full page is `hangar.html` + `src/ui/hangar.js`, grim dark
    style like the labs. Choosing another plane swaps the plane standing in the hangar (like `changeSeat`) and
    restarts the roll-out; best before the doors open (open question: allowed after, re-closing the doors?).
    A plane parked and waiting holds in the queue with a "LOADING" message until the page is closed.
  - **Loadout data:** `loadoutPresets` per plane in `planes.json` (2 to 4 named, preset 0 = today's `loadout`,
    fighters get "Bomb"/"Clean"); `p.loadout` is plain data (`[{hardpoint, weapon, count}]`) used by
    `armPlane` and `rearmBombs` in place of `def.loadout` when set; one `validateLoadout(def, list, weapons)`
    (hardpoint exists, bomb, weight <= `maxKg`, total <= `maxLoad`; invalid falls back to the default). Bots
    keep the default. Online: a guest sends plane + loadout in one seat request, the host validates both
    (plane allowed for the side) and locks the load when the plane leaves the hangar doors; this replaces
    the guest's current switch-plane request. `tests/net.test.mjs` must keep passing.
  - **Parking in (new animation):** land, taxi to your hangar, stop; ground crew grab the plane and **roll it
    in** (the roll-out reversed, `stepHangarExit` mirror, crew from `airfield.js`), then the hangar opens.
    **The farther from the hangar you stop, the longer the wait** (crew walk out, push further): a
    distance-based delay with tunables in settings.json and `TUNING.md`, so a good landing near the hangar
    is a faster turnaround. Needs the crew walk-out and push-in sprites.
  - **Settled 2026-11-06 (discussion after the page was built):** (1) planes are not tied to sides, so the in-game
    "strip" is just a plane picker over all planes (prev/next or a short list, optional nation filter), not a
    side list. (2) Choosing a plane after the doors have opened is allowed: the doors **re-close with the plane
    rolled back in** (a new roll-back animation, the roll-out reversed) and the roll-out restarts; the load stays
    locked only once the plane has left the doors. (3) Input is mouse and keyboard. (4) **Next build (step 3, own
    session):** the in-game compact panel (drawn over the game, using `hangar-logic.js`; `H` or a click expands to
    the per-hardpoint rows) and removal of the Esc plane switch. The roll-back animation and the park-in (step 4)
    come after. The owner will give opinions on the panel's design once it is built.
  - **Settled 2026-11-06, park-in (step 4, replaces the "stop and the crew grab you" idea above):** the hangar key is **H**
    (help moved to F1). **H on the ground, standing still (speed ~0, throttle closed) anywhere on your own airfield**
    calls the crew: the ground crew who service you walk out (the same crew, no second one; servicing is done while
    the plane is inside), push the plane to the hangar and **in nose first** (the turn into the hangar shows the
    nose-away frame, so the plane drives in rather than backing in; check the `turn` row's middle frame in the
    -frames sheets), the doors close, then the hangar panel opens. The farther from the hangar, the longer the wait
    (tunables in settings.json and TUNING.md). Opening the throttle cancels the call. The crew use the existing push-out
    sprites mirrored. The plane rolls out again when the panel is closed (or a ROLL OUT button), holding in the queue
    with a "LOADING" message; a respawn after death still rolls out by itself. H with the plane down or behind the
    doors opens the panel; H anywhere else (air, rolling, no hangar left) gives a snarky refusal (built).
  - **Layout and equipment ideas (discussion 2026-11-06, not built):** the hangar page grows to ~820 px wide, a left list of
    all planes (sprite + name, grouped by category, sorted by nation) and a right column of stacked sections BOMBS, GUNS, ENGINE
    (each only if the plane has real options), whole-plane presets and a pinned weight/effect footer. Facts per plane in
    `notes/hangar-options.md` and `notes/hangar-options-verified.md`. **Weight idea:** guns and ammunition get a weight (kg) and can
    be removed to save weight (a plane may fly with no guns); the weight bar covers bombs and guns; a plane lighter than
    standard flies better than today (so the current numbers are no longer the best case); guns and pods add some drag
    (speed). **Build plan: `notes/hangar-build-plan.md`** (weight model, data, stages, best-guess weights and what to look up). Engine choice only on the few planes that really had one; altitude-rated engines need an altitude power model.
  - **Out of scope here:** paint editor (milestone 9), visible bombs and bay doors (steps 4 and 5), fuel weight.
  - **Build order:** (1, done 2026-11-06) sim and online: `p.loadout`, `validateLoadout`, presets, seat request, tests; (2) the
    full hangar page; (3) the roll-out overlay and plane swap in the hangar, remove the Esc plane switch;
    (4, done 2026-11-06) park-in animation and distance delay.
- **Outline Lab (decided 2026-11-04; side view and plan view built 2026-11-05, auto trace built 2026-11-05; the pixel touch-up layer was dropped 2026-11-05):** a browser editor for plane (and later tank) outlines,
  `outline-lab.html` next to the Sound Lab, so outline work runs on the owner's screen instead of costing
  tokens on screenshots and re-measuring. Only the outline is edited; everything inside it (shading,
  glass, markings, canopy frames, guns, exhausts, paint keys) stays per-plane code in
  `tools/plane-models.mjs` as now. Flow: load a blueprint (kept in the private notes repo, never this
  repo, which GitHub Pages publishes); calibrate each view by clicking nose and tail (side) or the
  wingtips (plan), the editor knowing the real length and span, so tilted and rotated drawings work;
  **pre-fill the first trace automatically**: a type template (single-engine fighter, twin, later tank)
  laid over the calibrated drawing with each part's edges snapped to the nearest drawn lines, plus a
  brush to mask clutter (aerial wires, labels, other views); the owner corrects by dragging points (they
  snap to lines); Claude only helps where the auto-trace is stuck. Live preview: the real renderer
  (`plane-models.mjs` runs in the browser) shows the finished sprite at game size and x4 over the
  blueprint while dragging. Save to `data/outlines/<plane>.json` (the same edge/station tables the
  models use: fuselage top/bottom/width, canopy, fin and rudder edges, wing and tailplane edges, nacelles,
  wheel centres and radii); the gear goes into `planes.json` `wheels`. A **Build sprites** button has
  the local server run `tools/make-sprites.mjs` (no tokens); Claude commits and pushes when the owner
  calls an outline done. **The seven finished planes move onto outline files** (look unchanged), and the
  tanks use the same editor later. Details (markings positions etc.) stay in code in the first version.
  **Pixel control (both):** points move in 0.1 m steps over a visible pixel grid (one step = one
  side-view pixel, so a 1 px change is one drag); and (**dropped 2026-11-05, owner: not needed**) a pixel touch-up layer for final polish: the
  owner paints single pixels onto the rendered side-view sprite, saved apart from the model (e.g. in the
  outline file) and applied after every rebuild. Touch-ups fit only the side view (used in normal
  flight, also rotated); the roll, ground-turn and loop frames keep the model's look.
- **Outline Lab: gunner dots and turret mounts (decided and built 2026-11-07; see notes/outline-lab.md):** a draggable dot per crew/gun position in the Lab's side view, so nobody edits code and `planes.json` by hand for a gunner.
  - **Data:** one shared `points` list in the outline file (metres: d back from the nose, h up), one entry per dot: `{type, d, h, ...}`. Types now: `pilot`, `gunner`; later `rack`, `muzzle` etc. (the backlog "underside point features" reuses the list and the marker code).
    A `gunner` has `arc: [from, to]` (degrees, 0 ahead, 90 up, 180 back), `mount` (`open` | `box` | `dome`; `ball` with the first bomber that needs it) and `size` (m) for box/dome. Mounts can sit on top **and underneath** (belly, ventral): the barrel runs along the middle of the arc, and the mount shape is drawn on the side the arc faces.
  - **Lab:** dots in the side view ("Gunner 1", "Gunner 2", "Pilot"), plus a draggable wedge for the arc with a handle for each angle; mount and size in the panel; "+ add part" > Gunner adds a dot (and a `turrets` entry in `planes.json`) for a plane without one. Planes without gunners show nothing.
  - **Save** writes `armament.turrets[i].offset` and `arc` into `data/planes.json` (metres to world units relative to the pivot, like the wheels).
  - **Model code:** a generic helper in `tools/plane-models.mjs` draws crew sphere, short barrel and the mount from the dots; it replaces the hand-placed spheres/struts of bf110, pe3, ki45, blenheim and **ju87** (five planes, the Ju 87 has a gunner too) and the pilot spheres. Sprites stay identical until a dot is moved (rebuild and compare).
  - Heavy bombers (no models yet) get several gunner dots each (nose, top, belly, waist, tail) once they exist.
- **Outline Lab: automatic first trace (discussed 2026-11-05; replaces the "mask brush / type template snapped to lines" plan above):** the owner always fine-tunes by hand; the aim is a good head start and a solid base. Build in this order, each step useful alone:
  1. **Fit part to drawing**, a button per part plus **Fit all parts**. Starts from the New plane template (a scaled copy of a finished plane) or a coarse hand sketch, and moves each point along a ray the model already defines to the nearest strong edge in the drawing: station d fixed, look up/down for top and bottom h and sideways for half width; wing and tailplane z fixed, look fore and aft for le/te; fin h fixed. The rays are cast in calibrated model space (d, h, z) and mapped to picture pixels, so tilted, rotated and mirrored sheets work (also Turn 180°, several views on one sheet: the search window is small, outermost edge wins). The model's rules hold by construction (top and bottom share d, tables sorted, shared tip z through `fitPlanform`/`fitFin`). The result shows as a ghost over the drawing and is accepted as one undo step. Before the fit, show the template over the drawing so a bad calibration is noticed first. Side view first, then the plan view reuses the same station d and only looks sideways.
  2. **Automatic station placement:** sample the top and bottom profiles densely and simplify (Douglas-Peucker, tolerance half a sprite pixel, union of break points for the shared d), so a fit gives fewer, better-placed stations than the template.
  3. **Snap-to-line** for dragged and added points: slide along the point's allowed axis to the strongest edge within about 6 px (Alt turns it off). *Built and removed again the same day (2026-11-05): the owner found it not useful.*
  Edge map: plain canvas, Sobel edge strength (no direction) plus a background-colour flood for filled drawings like the camouflaged Czech Mosquito sheet; computed on load from the IndexedDB picture, never saved or committed. No new dependency. Logic as pure functions on grayscale arrays in `tools/` (like `planform.mjs`) so `node --test` checks them on synthetic images. Only outline JSON values change, only on accept; finished planes' sprites stay byte-identical. Automatable: wing, tailplane, fin, fuselage top/bottom, fuselage width outside the wing, spinner. Medium: canopy, nacelle. Manual: radiators, gun tray, wheels, hardpoints, fuselage width under the wing, pixel touch-ups. Ruled out: full contour tracing with marching squares (picks up all interior lines), ML segmentation (heavy, not deterministic), mask brush (the ray search with a small window covers it). Build in its own session. The pixel touch-up layer stays a separate later step.
- **Scroll-wheel camera zoom (built, owner happy with the feel 2026-11-04; in-fight tightening still a trial of option C to tune):** the wheel scales the camera's zoom through a
  player zoom factor (default 1, reset to 1 at each take-off and each respawn, not saved). `src/render/renderer.js`
  `updateZoom` multiplies the automatic target (speed zoom, dogfight zoom, look-around) by it.
  Zoom-out is relative to the camera's own zoom: up to `camera.wheelOutMax` (1.2) times it, never past
  `camera.fightZoomMax` (read live). Relative on purpose, so the speed zoom (the feeling of going fast)
  still shows when the player is zoomed all the way out; a fixed cap flattened it.
  Zoom-in goes further than 1 (tentative floor about 0.7; the buffers are sized for `MAX_ZOOM`, so a
  smaller view needs no new buffers, but terrain pixels get chunky when magnified, so check on screen).
  **During a fight the wheel may tighten the dogfight camera's zoom only by a limited amount** (new
  tunable, e.g. `camera.wheelFightTighten` about 0.25), so the farthest tracked plane can end up near
  or past the screen edge; the owner wants to feel this and then tune it, and may later allow more
  zoom than planned. Not decided yet: whether the wheel may eventually override the fight camera fully.
  Everything tunable (wheel step, smoothing, zoom-in floor, fight tightening) lives in
  `data/settings.json`, the tuning panel and TUNING.md. The only player-facing setting is the key mapping
  of the wheel in the Keys tab (`ACTIONS` in `src/input/keyboard.js`); no other menu entries. Free look
  keeps its own wheel zoom; hand the wheel to whichever mode is active. Zoom is a local view setting
  only (not in snapshots, nothing online). A test covers the fight-zoom rule.
  Built: `src/render/player-zoom.js` (the rules), `renderer.zoomBy` and the take-off reset in
  `renderer.js`, the wheel as the bindable pseudo-keys WheelUp/WheelDown (Camera zoom in / out), values
  `wheelStep` 0.12, `wheelSmooth` 3.5 (a spring, as the mouse look), `wheelMin` 0.7, `wheelFightTighten` 0.25 in the tuning panel.
  Checked in the browser pane on the ground (zoom range, Keys tab); the in-fight feel is for the owner to
  playtest. A trackpad sends many small wheel events, so it zooms faster than a notched wheel.

- **Player options stay few (built):** players get only General (volume, music, mute in background,
  fullscreen, dogfight camera, historical markings, gore), Keys and HUD (gunsight look, pilot names).
  Camera, shake, zoom, mouse look, radar outline, text size and the like are the designer's decisions,
  set in the data files and tuning panel only (the one exception: the scroll wheel's key mapping, below). Units are metric only. The game is muted while the
  in-game menu is open. At 1.0: decide the historical markings default (on for now) and hide the debug
  keys (V, T, F3) from the key list.
- **Sound Lab rpm finder (built):** a button on each engine clip in the Sound Design tab
  that analyses the clip and *suggests* its `rpm`. Detect and suggest only: an Apply button sets the
  field, nothing is written automatically, and the owner's ear decides. Method: windowed (about 0.25 s,
  overlapping) fundamental-frequency tracking by autocorrelation or harmonic product spectrum, firing
  frequency = rpm / 60 × cylinders / 2 (four-stroke), so it needs the cylinder count (check the plane
  data, else add it to `data/sound.json`). Shows the suggested rpm (median of the steady part), a
  confidence per window, an rpm-over-time plot (flat = steady and loopable, slope = sweep, spike to
  double or half = wrong harmonic, gap = unreliable) and the half/double candidates; an optional
  rough rpm typed by ear picks the right octave. Pure analysis code kept apart from the UI so it can be
  tested headless on a synthetic pulse train in `tests/`. Why: the crossfade in
  `src/audio/recordings.js` pitches each clip by `rpm / clip.rpm`, so a wrong or drifting number
  detunes the engine at part throttle.
  Built in `src/audio/rpm-finder.js` (tests in `tests/rpm-finder.test.mjs`). Beyond the plan: the loudness
  shape votes alongside the waveform, and a V12's banks make the autocorrelation land an octave low, so a
  missing-odd-harmonics check doubles it (on the idle clip: 284 → 569 rpm, matching its 57 Hz harmonic
  series). Known limits: the radial clips are too lumpy to measure (the tool says so), the cylinder count is
  an editable field because a shared build can cover engines with different counts, and the Lab's load of
  all recordings is very slow in the built-in browser pane, so the button was checked there only on the
  analysis, not clicked through in the Lab.
  Second finding, from the owner's ear on the Full clip: its sound repeats exactly every 23.1 ms, which is one
  revolution at 2600 rpm (6 unlike firings), so the first answer was 434 (2600 ÷ 6). The finder now offers
  the revolution reading (× cylinders / 2) among the alternatives, and with a rough rpm it checks revolution
  repeats too when nothing repeats once a firing (Full with rough 2600 → 2603; Cruise with rough 2000 →
  2330). The rough rpm now starts at the slot's planned rpm (a Full clip is taken to be a high rpm; clear the
  field to search everywhere), and a clip uploaded to an engine slot is measured at once, suggest only.
  Without a rough rpm the ear still has the last word.
- **Stack:** HTML5 canvas, plain JavaScript ES modules, no build step, a tiny local server
  (`node tools/serve.mjs 8080`). Chosen over Godot because Godot's web export lacks audio bus effects,
  and Web Audio suits the sound design.
- **Content outside the code:** plane, weapon, nation and settings data in `data/*.json`; sprites as
  PNGs in `assets/sprites/` (2 pixels per world unit, planes 4; paint applied by key colours); maps as
  **LDtk** projects (free level editor), with ground objects placed in the editor.
- **Simulation is pure and deterministic** (`src/sim/`, no DOM, no `Math.random`): each tick takes one
  command per controller, so online play only has to deliver commands.
- **Crewed planes are core:** a plane has seats (pilot, gunners, bomb aimer), each bound to a player or
  bot.
- **Workflow:** Claude builds, the owner directs and tunes with the in-game tuning panel (T).
- **Setting: 1943** (give or take a year). All six nations fighting with mature, distinct types, and
  the year of the dam raid, Kursk, the night-raid peak (Window, Schräge Musik) and the Continuation
  War. Planes, tanks and weapons should fit it.
- **Look: grim.** It's war: dark, muted, desaturated colours (dark earth, drab grass, smoky skies).
  When unsure, go darker.
- **Up to 4 players**, bots fill slots. Online networking decided later (PeerJS or a small server).
- **Nations:** UK, USA, Germany, Japan, Finland, USSR. Each gets 3 airframes (fighter, heavy fighter,
  dive bomber) with flavour: Japan light and agile, Finland tough, USSR rugged, Germany fast climb,
  UK tight turn, USA heavy armament.
- **Planes are 3D models rendered to pixel art** (`tools/plane-models.mjs`, run by
  `tools/make-sprites.mjs`): a few simple shapes each (fuselage, wings, tailplane, fin, canopy,
  spinner, gear), ray-cast to palette key colours with a crisp 1-pixel outline, so every angle (side
  view, roll, turning round on the ground) matches and any paint applies to all of them. Chosen over
  hand-drawn frames because of the many paint schemes and skins to come. The model has named attach
  points (exhaust, wing roots, wingtips) for weathering later.
- **Paint schemes, skins and weathering come later, on top of the model:** paint schemes per theatre,
  map and season (winter whitewash, desert, night black), with camouflage on the upper surfaces and a
  separate underside colour; unlockable paints and skins (cosmetic only, milestone 11); weathering as a
  paint layer with a wear amount (exhaust staining, chipped wing roots).

- **Sound split (built):** the shared sounds `clank`, `thunk`, `click` and `explosion` split
  into 13 entries so each can be tuned and replaced alone (table in `notes/sound-split-review.md`):
  `hitPlane`, `hitOwnPlane`, `hitGroundObject` (flak gun, MG nest, radar, tank), `shotDown`,
  `serviceDone`, `gunEmpty`, `fuelLow`, `radarTick`, `explosionPlane/Bomb/Shell/Tank/FlakGun`.
  Collapses, `thud`, `patter`, `shrapnel` stay as they are. New entries inherit cuts, gain and pitch
  but **not the done tick** (unticked = needs re-evaluation); `thunk`'s note goes with the old entry.
  Files stay shared at first; an upload makes a new file for that entry only. One build session, in the
  order hits, explosions, clicks.

## Done
- **Tanks by train (Gameplay, 2026-11-24):** build 2 of "Kursk map: longer, spaced out, a railway, tanks by train".
  On a map with a railway (Kursk) every side's tanks come by train; the waves bring only the trucks, which still
  leave the depot. `src/sim/trains.js`: `world.trains` (one a side on the line at a time) and `world.railway`
  (schedule, station held, line repaired); the wagons (`loco`, `tender`, `flatcar`, `flakWagon` in
  `data/ground.json`, sizes and supports matching `TRAINS_META`) are ground objects with `train` set, so hits,
  wrecks, drawing and online play work as for anything else (guests get them by the snapshot rules; test). A
  train comes in over its own edge, runs on the **bed** (the straight line along each drawn length of track, rim
  to rim over a bridge; each wagon tilts between its supports), stops at its **railhead**: the depot, or the
  middle station while that is `stationMargin` behind the side's front (the Balance Lab's front: halfway between
  both sides' most forward tanks or squads; held until the front is `stationMargin` back the other side, so it
  doesn't flap). The first time, the torn track from the depot to the station is laid again (torn lengths made
  whole, the missing ones put back). The tanks roll off one at a time down a **side ramp** (new sprite
  `unload-ramp`, drawn in `tools/kursk-sprites.mjs`, not yet seen by the owner), the train creeping a wagon
  forward each time; then it backs out. A blast hurts only the wagon nearest it (`blastGround`); a wrecked flatcar
  loses its tank; engine and tender are `indestructible` (the line can't be cut yet). The flak wagon shoots at
  planes like light flak, barrels turning. Dark coal smoke from the engine. New settings `trains` (tuning panel
  **Trains (Kursk)**, TUNING.md): first 15, interval 120, speed 30, flatcars 4 (capped by `waves.maxTanks`). The
  countryside map keeps its waves (tests, Balance Lab). Tests: `tests/trains.test.mjs`. Flown muted:
  `notes/kursk-train-unloading.jpg`. **Wave timings and depots checked** (headless 20-minute matches, 4 bots a
  side, seeds 1-3): the first trains stop at their depots at 20 s and are empty by 50 s; the first tanks meet at
  **3.8 - 4.1 minutes** (x 4750 - 5075), because the ramps (2390 / 7610) are 2,600 from the middle and tanks drive
  12 a second; later trains bring 1 - 3 tanks (the cap of 4 out). One side or the other holds the station from
  about minute 3 - 6 on, and its trains then unload at 4860 / 5040, right at the front. A swing of the front
  still stops a train short now and then (twice in seed 1). Depots left where they are; the slow first contact
  is the owner's call (start the first train nearer the middle, faster tanks, or depots further forward).
  **Not yet:** wreck sprites per wagon, steam and turning wheels, train sound, radio calls and radar markers
  (directors), bombing the track or a bridge.
- **Stalemate in the station town fixed (Gameplay, 2026-11-24):** the front stuck at Hill 252.2 with nobody dying.
  Rifle, MG and tank-MG rounds stopped in the scenery (station, elevator, trade row, ruins, even the track: thousands
  of rounds a match); now rounds fired from the ground pass scenery (`b.cause` in `bulletHitsGround`), planes' still
  wreck it. Tank shells burst far from anyone because a squad's hit box still spanned its fallen men; `squadHalf`
  now counts only the living. Test in `tests/kursk.test.mjs`.
  Plane wrecks lying on the ground (burning after a crash-landing or bail-out) also caught ground fire; those
  rounds now pass too (`stepBullets` in `src/sim/weapons.js`), planes' rounds still strike them. Test in
  `tests/bailout.test.mjs`. Tank and gun wrecks never caught rounds (the hit checks skip anything destroyed).

- **Firefox back to 120 fps (UI, 2026-11-24):** the owner's Firefox fell to 30 fps after the Kursk map was
  stretched to 10,000, Edge stayed at 120. Cause: the hill ridges were cached as one canvas as long as the ridge,
  and the near ridge grew to 10,700 px wide (far ridge 5,700; before the stretch 7,100 and 4,100), too big for
  Firefox's GPU canvas. Now each ridge is cut into 2048-px tiles and a frame copies one or two
  (`ridgeTiles` in `src/render/renderer.js`); the look is the same. New A/B tools: `?bench` (starts by itself
  without sound, times 4 s per run with one part left out, table on the page and in the tab title) and finer
  `?skip=` names: `skyfill`, `bgclouds`, `ridges`, `ridgetiles` (the old one long strip). Bench at 2560x1440
  full screen, fresh profiles: Firefox 109-120 fps with tiles, 25 with the long strip; Edge 110-120 either way.
  Owner to confirm with F3 in their own Firefox.
- **Kursk map stretched to 10,000 (Design, 2026-11-24):** step (b), build 1 of "Kursk map: longer, spaced out, a
  railway, tanks by train". `maps/kursk.ldtk` made once more by `tools/scratch/make-kursk.mjs` (the owner had not
  edited it; it is theirs again now) and its guide redrawn. Germany left; each half from the edge: airfield
  (140-560), an open run of about 1700 with a steep 80-wide balka, the depot (2280-2470, tree belt), the forward
  position about 250-400 ahead (village with the windmill 2705-2955, orchard Pak line to 3350, the railway balka in
  front at 3380), about 500 of bare no man's land, the middle 3850-6150: wheat (430, landable), **Hill 252.2 as a
  long rise** (40 over 1400) with the **station town on its crest, the elevator at exactly 5000**, the collective
  farm at its Soviet foot, sunflowers (430). The USSR mirrored (church; ZiS-3 battery dug in on the steppe behind
  its railway balka with birches: an 80-wide balka has no floor for two guns, so the battery left its old wide
  balka, which the line could not cross). **The railway:** 186 `Track` lengths edge to edge, 12 `TrackTorn` in
  no man's land (every fourth length missing), a `RailBridge` over each of the four balkas. **Gentle ground:**
  `terrainAmplitude` 12 (was 60), a shallow dip (-12 over 1000) at each forward position; steepest 0.117 on the
  track, 0.14 anywhere outside the balkas (was 0.68). New zone **`Rise`** (`src/sim/terrain.js` `addRises`, LDtk
  piece with a `height` field; `src/content/ldtk.js`): a half-cosine swell or dip laid over the ground. Decor
  ignores the track lengths when finding room (`src/sim/decor.js`), else the line would block every tree and izba.
  Tests: `tests/kursk.test.mjs` (crest in the middle, areas apart, line edge to edge, bridges, torn track only in
  no man's land, no steep track), `tests/zones.test.mjs` (a rise). Seen in the game in free look (town on the
  crest, track over the bridge: `notes/kursk-long-town.jpg`, `notes/kursk-long-bridge.jpg`); frame rate not measured on a visible screen (186 more sprites). **Not yet:** the
  owner's flight; then build 2 (tanks by train).

- **Kursk train sprites (Design, 2026-11-24):** step (c) of "Kursk map: longer, spaced out, a railway, tanks by
  train": a BR 52 Kriegslok and a Soviet Er 0-10-0, their tenders, a flatcar each carrying the Panzer IV H / T-34
  sprite, a Flakvierling flak wagon and a quad Maxim one (guns as turnable sprites), at the tanks' 10 px a metre;
  in `tools/kursk-sprites.mjs` (`KURSK_TRAINS`, `TRAINS_META`), editable in the Pixel Lab, not in the game until
  build 2 (what it needs: that Decisions entry). The old locomotive, tender and flat-wagon drafts are gone. Looks
  approved by the owner (`notes/trains-preview.png`).
- **Kursk railway scenery (Design, 2026-11-24, `594e9d2`):** step (a) of "Kursk map: longer, spaced out, a railway,
  tanks by train": whole track and torn track (48-unit lengths that tile and are drawn turned to the slope, `tilt` in
  `data/ground.json`), a timber trestle bridge drawn for an 80-wide balka and its wreck; sprites in
  `tools/kursk-sprites.mjs`, ground types, LDtk pieces `Track`, `TrackTorn`, `RailBridge`; looks approved by the owner
  (`notes/railway-preview.png`). Placing rules for the map session are in that Decisions entry.

- **Troops no longer stand still for good (Gameplay, 2026-11-18, `c8af0c7`):** two squads down to their rear men
  counted as touching (measured by full width, fallen men included), so behind a crest neither could shoot and both
  stood "in a fight" forever with every squad behind queued up. `holdUp`/`enemyAhead` in `src/sim/army.js` now
  measure units by their living men (`reach`, `clearTo`); test in `tests/army.test.mjs`. Checked: tank shells are
  not stopped by buildings (only enemy units and the ground); misses on Kursk were hills.

- **Last old sprites on Kursk replaced (Design, 2026-11-24; the owner disliked the triangle tents):** tents by
  nation in `tools/kursk-sprites.mjs` (`KURSK_TENTS`, 32x16 as before): `tent-germany` (Zeltbahn panels in the
  splinter pattern, low walls, front rolled up) and `tent-ussr` (khaki wall tent with a stovepipe; also the plain
  tent for every other nation), each with a collapsed `-ruin` as its wreck (`data/ground.json` looks); the old
  `tent` sprite is deleted. Two palette keys for the Soviet tarpaulin (`*`, `?`). In the Pixel Lab ("Airfield and
  supply") and at the end of the `?showcase` row (standing and wrecked, both sides). Kursk woods now grow oaks and
  birches only (no countryside `tree`). The bomb is redrawn as a 1943 general-purpose bomb (ogive nose and fuze,
  band, box fin; same 14x6 and pivot). Tents seen in the game in the showcase row; the new bomb not watched falling.
  Preview: `notes/tents-preview.png`.
- **Smoother ground, nothing floating (Gameplay, 2026-11-18; the owner's look at the Kursk map: sharp steps, one
  too-steep slope, buildings half in the air):** structures closer than `pads.merge` (15) share one level pad (own
  pads at their own heights made terraces with cliffs between, and overlapping pieces such as the trade row and the
  ruin hung over the step); pads ease into the hill over 50 (was 40); small pieces (`"pad": false` in
  `data/ground.json`: trees, wire, hedgehogs, poles, stooks, sunflowers, windsock, haystack, wattle, hedge, wall) get
  no pad and follow the slope; every static piece is drawn standing on the lower end of its footprint (izbas the
  game places in villages had no pad and hung by up to 3); the finished ground is rounded off (`zones.smooth` 8,
  `smoothPasses` 3; pads, runways and rivers keep their shape); balka sides slope over 60 (was 40). Measured on
  Kursk: steep spots (slope over 0.6) 9 → 1 (the hill's foot by the station, 0.68), pieces hanging over 2 units
  2 → 0 (worst 1.2, a tree). Countryside fields all still landable (436-500). Tuning panel (Structure pads: Share a
  pad within; Landscape zones: Ground smoothing, passes), TUNING.md, guide pictures redrawn. Two tests fixed that
  depended on the old ground by chance: the truck test now checks "not passed" when the second truck unloads (both
  drive home empty afterwards), the patrol test allows a 2 s brush with flak reach (backlog "Bots creep into heavy
  flak on patrol"). Not seen in the game after the last change (the browser pane was hidden); checked by numbers.
- **Cloud layer look: heaped banks (Gameplay, 2026-11-18; Decisions, "Cloud layer look"):** the column painter with
  four stripes is replaced by heaped banks, painted pixel by pixel into the chunk cache (`cloudChunk` in
  `src/render/renderer.js`): crowns, three rows of dim heaps inside, a bulging belly, five tones with a 4×4 Bayer dither,
  calmer light (`CLOUD_RIM` 0.45, `CLOUD_CROWN` 0.75), a few loose puffs past an end. **Ends, changed from the mock-up
  after seeing it in the game** (a pointed tip read as a wedge, a round one as a wall): like cumulus, the base stays nearly
  flat and the top comes down over it. `layerAt` (`src/sim/clouds.js`) makes that shape over `taper` (new setting, 60
  world units, tuning panel "Bank ends") from the nearest gap, and `cloudAt` now counts depth only, so a plane hides
  where cloud is drawn. Chunks are 256 px (about 5 ms each to paint) and the next one at each side is painted ahead, one
  a frame; per-frame cost about 0.02 ms. `?skip=cloudcache` is gone. Pictures: `notes/cloud-heaped-ingame.jpg`,
  `notes/cloud-heaped-strip.png`. Not yet flown through by the owner.

- **Kursk map, first pass (Gameplay, 2026-11-17; Decisions, "Direction: the front", "Kursk map, first pass"):** a
  blockout to fly before the rest of step 4 is discussed. **`?map=<name>`** picks a map from `maps/` (default
  kursk since 2026-11-18, the owner's call; `?map=countryside` for the old map, which the tests and the Balance Lab still use; a guest must open the same one as its host). **Balka zone** (`src/sim/terrain.js` `cutBalkas`): a dry
  ravine, rims levelled, floor cut `balkaDepth` 22 below them with sides sloping over `balkaSide` 40; cut before the
  structure pads, so a gun in it stands on the floor (settings `zones`, tuning panel Landscape zones, TUNING.md, test in
  `tests/zones.test.mjs`). **`maps/kursk.ldtk`** (guide `maps/kursk-guide.png`), 6000 wide, style `steppe` (a new level
  field), dusty summer sky, made once by `tools/scratch/make-kursk.mjs` (refuses to run over the file; the map is the
  owner's now, edited in LDtk; countryside untouched): seed 2093, picked so the middle is a hill about 30 above the
  station and the farm. Germany left (airfield 140-560, radar at the edge, 2 heavy and 1 light flak there; depot 1200
  in a tree belt with 2 heavy flak; forward position: izba village 1590-1820 with a windmill, the orchard east of it
  with 2 anti-tank guns, 3 light flak, 2 MG nests, 2 squads, dugout, wire, hedgehog), wheat field 2240-2640, the
  middle without guns (station hamlet, water tower, elevator, trade row, a shelled house, Hill 252.2 as a Ridge
  2880-3120, the collective farm's cowsheds, telegraph poles), sunflower field 3360-3760, and the USSR mirrored (a
  church instead of the windmill; the ZiS-3 battery, a light gun and a squad down in a balka 3910-4130 where the
  Germans have their orchard; mine sign, more wire). Two open-steppe balkas (930, 4940). The fields are kept clear
  to land on. No sim changes: waves from the depots, the front where the tanks meet (they met on the hill in the first
  look). `tests/kursk.test.mjs`: the map loads, both sides armed, the hill, waves roll. **Not yet:** the anti-tank
  ditch and trenches (no pieces), the railway itself (poles only), the five targets as targets.
- **Trucks drive into anti-tank guns' reach (Gameplay, 2026-11-17):** trucks unloaded about 300 short of any enemy,
  out of a gun's reach (260), so the guns almost never shelled a truck. `shouldUnload` in `src/sim/army.js` now
  leaves anti-tank guns out of the dismount-range check (`enemyAhead(world, u, 'atGun')`); a truck still unloads for
  other enemies, when stuck at the gun (`holdDismount`) or when hit. Owner chose this option (2026-11-17) over a longer
  gun reach. Test in `tests/atgun.test.mjs`; `TUNING.md` updated.
- **Outline Lab "Build sprites" error text (Planes, 2026-11-17):** the failure ("Command failed: make-sprites.mjs blenheim") did not reproduce on a fresh server, so it was most likely a stale `tools/serve.mjs` (restart it). The server (`buildSprites`) now sends the generator's own output and the failure (`error`: exit code, timeout) apart, buffer 64 MB, and the lab shows the last four output lines.
- **Easy bots no longer crash on their own after flak damage (Gameplay, 2026-11-17):** re-measured, not rebuilt: 0 own-fault
  crashes in 70 easy-bot runs (40 German, 30 British, 180 s each, bots still hit by flak), so the guns, damage and flak passes
  since 2026-11-11 fixed it. `tests/bots.test.mjs` now checks own-fault deaths at every level, easy included.
- **Returning vehicles keep a gap (Gameplay, 2026-11-17):** trucks (and engineers) driving home used to skip the
  column queue and could drive through each other. `holdUp` in `src/sim/army.js` now gives a returning unit a
  queue check against others of its side heading the same way (it follows the one ahead at its pace, gap from the
  def); outgoing units and ones heading the other way are still ignored. Test in `tests/trucks.test.mjs`.
- **A6M5 Zero sprites (Planes, 2026-11-17):** the Zero flies as a plane of its own, no longer with the Ki-43's
  sprites. Outline measured off the owner's 3-view and approved (`data/outlines/a6m5.json`; guessed: the belly
  under the wing and the canopy width); model `a6m5` in `tools/plane-models.mjs`: black cowl, the Model 52's
  individual exhaust stacks, the many-framed greenhouse, the break joint behind the cockpit, wing cannon barrels,
  Navy hinomaru with a thin white surround (`hinomaru(..., inner)`), yellow inner leading-edge strips. Colours
  are Japan's paint in `data/nations.json`. `data/planes.json` `a6m5`: sprite, nose, exhaust and wheels
  refitted from the model.
- **Ki-43 retired (Planes, 2026-11-17):** `retired: true` in `data/planes.json`: the hangar doesn't offer it
  (offline or as an online guest), bots don't pick it, it has no hangar card, and the tools' default plane lists
  name the Zero instead. It stays in the data (outline, model, sound, `?plane=ki43`) as the template for other
  Japanese planes. Not part of balancing.
- **Keyboard control of the menus (UI, 2026-11-17):** the arrow keys move through the title, setup, options and
  pause screens by where the controls sit (`src/ui/menu-keys.js`); the first press only shows where you are (the
  screen's main button, outlined in gold), Enter presses, Esc goes back (now also from the setup and join screens
  before a match). Left and right step a list's pick (bot skill, planes per side) and a slider; in a text box they
  move the caret. Off while a key is being rebound. The hangar keeps its own keys.
- **Anti-tank guns (Gameplay, 2026-11-17; Decisions, "Direction: the front"):** `atGun` in `data/ground.json`, LDtk piece
  `AtGun` (with a team), tuning panel, TUNING.md, `tests/atgun.test.mjs`. The 7.5 cm Pak 40 (Germany; also the stand-in for
  the other nations) and the 76 mm ZiS-3 (USSR), dug in: a mount, a barrel that turns and a wreck each, drawn from the
  drafts in `tools/kursk-sprites.mjs` and editable in the Pixel Lab (`notes/atgun-preview.png`). Facing the enemy, they
  shell the nearest enemy tank or truck ahead in reach and in sight (lead, the tanks' own shells), never planes. A crew of
  four: bullets striking the gun can find a man, blasts reach them in the pit, each man lost slows the loading, and with
  the last one down the gun is lost. Tanks stop to fight one as soon as their gun reaches it and shoot it first; rifles
  and MGs shoot its crew; bot planes go for it (bombs, or guns on the crew), first when it holds their tanks, but not
  under enemy flak. Numbers: reach 260 (a tank's 170), reload 5 s, shell 60 (two hits on a tank), gun hp 70. Alone, a gun
  beats a 2-tank wave (losing men) and falls to 3 tanks. **Placed** one a side on today's map (1825, 2855: the gap between
  the forward MG nest and tent; the landing fields and pads leave no room for a second). **Balance look**
  (`tools/atgun-check.mjs`, 24 matches with and 24 without, `notes/atgun-check-2026-11-17.txt`): the front still moves
  (furthest from the middle 891 against 1022, swing 1170 against 1264); per match the guns knock out 3.2 tanks and are
  lost 0.8 times of 2, after about 13 minutes, 17 of 18 times to tanks, once to a plane. No existing unit changed. Seen in
  the game: both looks, a gun knocking out a tank, a gun lost to its wreck. Not yet: trucks stop to unload about 300 short
  of an enemy, out of the gun's reach, so it rarely shells them; a gun line (several guns) waits for the Kursk map; the
  crew are drawn on the sprite (two men) whatever their number.

- **Rain and searchlights (Gameplay, 2026-11-17):** **rain**, looks only: a match has it with `clouds.rainChance` (0.35),
  as heavy as a roll from its seed; thin grey streaks fall from the layer's banks to the ground with a faint veil under
  them (`?rain` forces it). **Searchlights** for night fighting to come: `searchlight` in `data/ground.json` and a piece in
  LDtk; the German 150 cm Flakscheinwerfer and the Soviet Z-15-4 (mount plus a drum that turns, both in the Pixel Lab).
  They burn only with `rules.night` (`?night` darkens the scene): sweep the sky, catch a plane that crosses the beam and
  follow it; a caught plane is marked `litBy` for the guns when night comes; cloud hides a plane from them.
  `tests/searchlight.test.mjs`. Seen in the game: the night with a beam, the rain under a bank. Not yet: a night map,
  what being lit does (flak at night), searchlights placed on a map.

- **Cloud layer (Gameplay, 2026-11-17):** as decided (Decisions, "Clouds"): `src/sim/clouds.js`, settings `clouds`, tuning
  panel **Clouds**, `tests/clouds.test.mjs`. One broken layer at 750-850 drifting along the map; each match rolls its cover
  (0.4-0.8) from its seed. A plane inside is hidden from bots' and gunners' eyes and fades out on the other players'
  screens; it sees out as usual. Shown again by firing (1.5 s), burning, smoking below 40% hit points, a gap, and nearer
  than 45 units (fades in fully in 0.2 s). Radar plots it as before. Heavy flak fires as always; its fix builds at half
  speed through solid cloud unless its side's radar works. The Bf 109 and P-47 bots patrol in the layer. Online: the
  same sky on every screen. **Measured** (`notes/height-count-2026-11-17.txt`, third run): fights still fall 72% low,
  25% mid, 3% high; Bf 109 45 -> 48%, P-47 32 -> 33% exchange share. The layer alone does not pull fights up; the
  events (transports mid) and flak placement still have that work to do. Not yet: the owner's test flight.

- **Pixel Lab, per-nation hangars and guns, steppe style (Planes, 2026-11-17):** `pixel-lab.html` (linked from the Outline
  Lab): a pixel editor for the scenery drawn in `tools/kursk-sprites.mjs`, listed by category; a saved sprite lives in
  `data/pixels/` and replaces the drawn one. **German and Soviet hangars** with all 15 door steps, the old hangar's size
  (88x36) and door opening exactly (`hangar` looks). **Gun barrels are sprites now** for a nation's own gun (`barrel
  { sprite, pivot }` in a look): the mount and the barrel are two sprites, both editable; the game turns the barrel about
  its pivot. Heavy flak (Flak 36, 52-K), **light flak** (Flak 38, 61-K) and **MG nests** (MG 34, Maxim) per nation. **Steppe
  style** (`map.style === 'steppe'`, a level field `style` once the Kursk map exists; `?style=steppe` to try it on today's
  map): a low horizon instead of the hills, and decor of tree belts, wattle fences, oaks, birches, poplars and izba
  villages instead of hedges, walls, pines and the barn. New trees: tree belt, oak, poplar. Seen in the game: the German
  hangar with a plane rolling out, the Freya, the bare horizon; not yet seen: the barrels turning, the steppe villages.

- **Kursk map assets (Planes, 2026-11-17):** drawn in `tools/kursk-sprites.mjs` (previews: `notes/kursk-assets-preview*.png`).
  **In the game** (sprites, `data/ground.json`, a piece in LDtk, own wrecks; `tests/scenery.test.mjs`): 28 kinds of
  neutral scenery (izbas, shed, cowshed, church, windmill, well, haystack, wattle fence, station, water tower,
  telegraph pole, merchant's house, trade row, town soviet, grain elevator, shelled house, apple tree, birch,
  sunflowers, stooks, dugout, hedgehog, wire, mine sign, windsock, stores), and a nation's own look (`looks` in
  `data/ground.json`) for the heavy flak (8.8 cm Flak 36 for Germany, 85 mm 52-K for the USSR), the radar (Freya,
  RUS-2) and the depot. Nothing is placed on a map yet: the owner places them in LDtk when the Kursk map is
  drawn. To look at them: `http://localhost:8080/?mute&showcase=1420` stands them in a row (free look starts there
  once the plane is out). **Still drafts, not in the game** (need more than a sprite): the Pak and ZiS nests (the guns themselves are in: Done, "Anti-tank guns"),
  bunkers, DZOT, pillbox, dug-in T-34, trenches (new behaviour); paratroopers, locomotive, tender and wagons
  (the director's events and a track); burning wheat, dust and smoke frames (effects); the per-nation hangars (14
  door frames each); the **Ju 52, Li-2, He 111 H-16 and Pe-8** (outline files `data/outlines/ju52.json`, `li2.json`, `he111.json`,
  `pe8.json`, built by the general model `multi` in `tools/plane-models.mjs`: no markings, windows or panel lines yet; the two
  transports' side views measured by eye off the owner's 3-views, the two bombers from published dimensions; all four to be
  fitted in the Outline Lab, then `data/planes.json`; sheet `notes/kursk-assets-preview-4.png`; the He 111 and Pe-8 since
  remeasured off the owner's 3-views); the other nations' heavy bombers **B-17F, Lancaster, He 177 A-3, G4M1** the same way
  (`b17f.json`, `lancaster.json`, `he177.json`, `g4m1.json`: published dimensions only, the owner supplies 3-views later;
  sheet 5); **Tiger and SU-152** (`data/outlines/tiger.json`, `su-152.json`: starters from published
  dimensions, to be fitted over the owner's 3-views in the Outline Lab, then the tank roster). The guns' and the
  timber wrecks' looks are a first pass.

- **Milestone 8 step 2: light and heavy flak (Gameplay, 2026-11-16):** today's `flak` is now the **heavy gun**: blind below 400, reach 1250 in a cone over itself (`minElevation` 0.7: about 830 either side at 700 up), a burst every 3 s. Its gunners work up a **fix**: shells are laid up to 120 off a new target and creep in to about 8 over 10 s of straight flight (`missFar`, `missNear`, `fixTime`); any change of course or speed beyond `fixSteady` shakes it off (`fixLoss`). Heavy shells burst on the time fuse alone (no burst on passing a plane, which turned every shell laid short or long into a hit). Measured: 16 s straight over the two heavy guns costs a fighter about 35 hit points at 700 or 1000, a weaving plane nothing. New **light gun** `lightFlak` (`src/sim/defences.js`, on the MG nest code): all-tracer bursts, 280 rpm, 2.2 a round, reach 400, ceiling `maxAltitude` 350, planes only; a straight pass costs about 60 at 150 up and 35 at 300 (MG nests: about 11). Between 350 and 400 neither reaches. Sprite `lightflak` hand-pixelled in `tools/make-sprites.mjs`, about 1.4 times real size to be readable (picture: `notes/light-flak-outline.png`; the owner said yes to the look, 2026-11-16). **Map** (`maps/countryside.ldtk`, new entity `LightFlak`): both heavy guns stay by each depot; three light guns a side, two in the village (1590, 1745 and 2935, 3090) and one by the depot (1235, 3445). **Bots** read both kinds through one reach rule (`reachAt` in `defences.js`: `flakDepth` and `flakLine` in `ai.js`), so at patrol height (220) only the light guns stop them and above 400 only the heavy ones. Sound: the light gun plays the 20 mm cannon voice lowered until it gets its own in the Sound Lab. Tuning panel and TUNING.md updated; tests for reach, the creep and the light gun in `tests/defences.test.mjs`. All numbers are starting points. **Still open:** the owner's test flight; the Balance Lab's numbers will shift (heavy flak no longer touches the low band).

- **Low band tests; sim speed checked (Gameplay, 2026-11-16):** Jonatan's sim speed fixes checked on the owner's machine (34% faster at 8 threads, results identical; the 6 MB worker nursery only past 8 threads). Low band tests on 16 threads: stats can't beat the Spitfire low; its edge is firepower; nothing applied, balance left for milestone 8. New tools-only `FF_WEAPONS` override (gun numbers in the test tools). Notes: `notes/sim-speed-check-2026-11-16.txt`, `notes/band-check-2026-11-16.txt`.
- **Per-band tuner, stage 3 (Gameplay, 2026-11-15):** `tools/tune-bands.mjs` + `src/balance/band-tuner.js` tune the six main fighters one height band at a time to the band targets (levers: `bands` power and turn, one peak per plane, the Bf 109's rated height). First run settled in 4 h 18 min: low gap about 35 → 28, mid 6 → 4, high on target; the low band stays short (low planes about 50% against the mid planes, P-47 31-36%). Record `balance/results/2026-11-15-17-35-37-tune-bands.json`; Zero (low turn 0.94, half the step) and Spitfire applied 2026-11-16, the P-47 turn lift dropped (owner). Findings: `notes/tune-bands-2026-11-15.txt`.
- **Main fighters per height band, stages 1-2 (Gameplay, 2026-11-15):** thin air hits turning harder above the rated height (`flight.turnPower` 0.375 → 0.8, new `slowPower` 1); tools-only `airOffset` (`FF_FLIGHT`) tests a fight high up (fought high the P-47 beats the Spitfire 55%, not 31%). Decision "Main fighters tuned per band": six main fighters, two per band (low B-239, La-5FN; mid Spitfire, Zero; high Bf 109, P-47). `tools/band-check.mjs --bands low,mid,high` measures each band. **Per-band stats** (`bands`: power and turn at `flight.bandHeights` 300/600/1000, `bandAt` in `src/sim/air.js`), two hand passes, Bf 109 rated 600 → 850: high band on target, low and mid within about 5 points, P-47 low 31-34% (floor 35). Each main fighter has a `band` field; the HUD height bar is green at it and fades to orange toward the ground or the ceiling (HULL colours). Bots turning back home no longer ratchet upward (as patrol until 2026-11-12). Owner test flight: fun, band edges not felt in a fight. Arena stats count planes shot down by height (`shotDownAt`). Numbers: `notes/band-check-2026-11-15.txt`. Next: the tuner (stage 3).
- **Hold-height rule for the dive planes: tried, not kept (Gameplay, 2026-11-15):** a band floor (0.6 x rated height) under which they neither turn-fight nor follow an enemy down. P-47 against the Spitfire 22% → 10%, its kills more than halved; the turn fighters climb after them and still win. Reverted; `FF_TACTICS` (tools) kept for trying a tactic. Numbers in the "Balance by height band" decision.
- **Dive planes forced to climb to their band: tried, not kept (Gameplay, 2026-11-15):** `bandClimb` 0.6 / 0.8 / 1 forced for the boom role in `ROLE_FORCED` (`src/sim/tactics.js`). Every value made it worse: P-47 arena share 32% → 25 / 23 / 22%, Bf 109 40% → 41 / 40 / 37%, duels 19 → 19 / 17 / 15 of 25. Reverted; code unchanged. Diagnosis: the climb is not where they die; in the arena they mostly turn-fight (style 0.5's fallback), see `notes/boom-and-zoom-diagnosis.md`. Numbers in the Decisions entry; the next step is the owner's call.
- **Night run after the dive fix; Spitfire toned down (Gameplay, 2026-11-13):** night run on half the cores (`tools/night-tune-half.cmd`, 4 h 15 min). Retrain: only the La-5FN changed (`bandMargin` 350 → 600, `emergencyUse` 1). Tuner: 7 changes on four planes; all together they broke five duels (19 → 15 of 25: the Zero and B-239 lost their turn fights against the P-47 and Bf 109), so **only the Spitfire's were applied** (hp 105 → 89, `stallSpeed` 54 → 59, `slowTurnSpeed` 110 → 105): checked alone on fresh seeds, Spitfire exchange share 66% → 59%, duels still 19 of 25, high-p47-v-spitfire now passes; the record notes the partial apply. **Still open, needs a talk:** the Bf 109 (40%) and P-47 (32%) stay underdogs and the Spitfire is still above even; the tuner cannot move them within ±15% (a historical variant or gun fit, wider limits, or accepting it). The owner test-flies once the planes are in place, not before.
- **Bots fly the dive and zoom (Gameplay, 2026-11-13):** after the night run (retrain found nothing; the tuner's 11 changes held, not applied) six faults in the dive-plane flying fixed in `src/sim/ai.js`: the head-on break killed the pass's fire 250 out (now 0.4 s against the dive target), a half loop after the pass stalled the P-47 (high up it now runs on and climbs, keeping 10 faster than the chaser), a mid-dive climb rule, radar steering at the lookout edge, and nose bobbing in the wingover. Low fights unchanged on purpose (`HIGH_FIGHT` 450). Duels **13 → 18 of 25** (32 seeds), none lost; P-47 hits on its passes 2-6x, stalls about halved. The Bf 109 on the Spitfire and La-5FN still loses (speed parity, numbers). Details: `notes/boom-and-zoom-diagnosis.md` "The dive-and-zoom flying". Next: a new night run (retrain + tuner) on the owner's go; the held tuner record is now out of date. Tests pass.
- **Fighter design pass built, the tuner air-to-air (Gameplay, 2026-11-12):** as decided the same day (Decisions,
  step 4, "Changed 2026-11-12 late"). **Propeller physics:** a propeller's pull falls with speed (`flight.propFall`,
  `propSpeed`, `propStatic`; `src/sim/air.js` `propAt`), so climb, top speed and dive separate (the dive is mostly
  drag); every plane refitted by `tools/fit-planes.mjs` (the six fighters to `balance/design-targets.json`, the rest
  `--keep` to fly as before), gear and flaps 70% drag. **The Zero (A6M5)** replaces the Ki-43 in the roster
  (Ki-43 sprites as a placeholder, backlog; 2 x Type 99 Mk 2 + 2 x Type 97). **Firepower:** P-47 six guns, .50 +15%,
  Hispano 3.6; every fighter pair kills in 1.3-2.75 s. **Card corrected** by physics and history (P-47 not slow low,
  the best dive; La-5FN fastest low, dives second). **Bots:** patrol reversals on full throttle, speed built
  going down, `bots.rushExit` 1.3 (the new physics had them ratchet up to 900). **The tuner** flies the arena
  4 v 4 and measures the exchange share (45-55% even, no matchup past 70/30), with its own confirm (fresh seeds,
  easy, ace). **Hangar plane card:** bars for the seven attributes (`data/plane-cards.json` from the plane sheet,
  `tools/plane-cards.mjs`), how it wins, the speeds that matter. Details: `notes/fighter-design.md`,
  `notes/auto-tuner.md`. Tests pass.
- **Plane roles step 4, part 4: the auto-tuner built (Gameplay, 2026-11-12):** as revised the same day (even front push for the six fighters, duels reported, roles as identity). **Levers** (`src/balance/levers.js`): multipliers on `data/planes.json` in 5% steps, ±15% at most: thrust, drag, rated height, turn rate, slow-turn bonus and speed, turn bleed, stiff-controls speed, stall speed, hp, engine vulnerability, ammunition, convergence, emergency boost (`maxSpeed` and `toughness` left out: a reference and collisions only). **The search** (`src/balance/tuner.js`): the plane furthest from even (±10 m), one lever step at a time, screened on 2 then 8 seeds, the best two checked on 30 (50 when borderline), kept only beyond the noise; paired matches cached, so nothing is flown twice. **Guards:** identity on the plane sheet (strengths keep their top two), style (kills from above for boom planes, level for turn fighters), mild counters (no matchup past about 70/30 getting worse). **The run** `node tools/tune-planes.mjs --hours 8` (or `tools/night-tune.cmd` through `tools/night-start.ps1`): before checks, gate, tuning while time allows, confirm with the tuned numbers (`FF_PLANES` env for `tools/balance.mjs` and `tools/duels.mjs`; `tools/balance.mjs --skill`), checkpoint and `--resume`. **The report** in the Balance Lab's Results tab with test flights, before/after, each change and why, matchup grid, duels, easy and ace, plane sheet, and **Apply / Undo / Discard** (nothing written before Apply). Tests: `tests/tuner.test.mjs`. Details: `notes/auto-tuner.md`.
- **Plane roles step 4, part 3e: the owner's test flights (Gameplay, 2026-11-12):** the owner found the bots ran away (hardly any dogfighting) and the Stukas climbed in the patrol sawtooth without bombing. **Bots fight the player:** a boom bot never dives away (extend) from a human on its tail, and a human counts `bots.playerPull` 300 nearer when a bot picks whom to fight (it had chased the wingman); near the player they now fight it 70-85% of the time (was ~55%). Player-only on purpose: making the boom planes fight back in general cost 3 duels (16 → 13, Ki-43/B-239 lose to the P-47), so bot-only duels, the Balance Lab and the tuner are unchanged (duels 16 of 25, identical). **Stukas bomb:** a dive bomber with bombs reaches `bots.bomberRange` 3500 and goes for tanks under flak (bombs 0.8 → 8.8 a run, no patrol, deaths unchanged). Owner: "Better", maybe too easy against the player (backlog); the Stuka fix is not flown by the owner yet (backlog). No retrain. Details: `notes/bot-roles.md` "Part 3e". Tests pass.
- **Plane roles step 4, part 3d: skill levels and the rest of bot life (Gameplay, 2026-11-12):** `tools/duels.mjs --skill easy|normal|ace` (easy 9, normal 16, ace 18 of 25), `tools/skill-order.mjs` and `tools/bot-life.mjs`. Ace lost to normal (turnFight 1 bled speed): **ace turnFight 0.5**, order now ace > normal > easy (normal v easy 0.78, easy still wins a quarter). Dive bombers no longer turn-fight (`bots.bomberFightRange` 450: bombs 0.4 → 2.3 a run). The patrol reversal creeps up to 900+ (half loop bleeds speed): hysteresis (`rushExit`) and a split-S (`patrolSplitHeight`) both tried, both left off (cost a duel / more flak deaths); details and ideas in `notes/bot-roles.md` "Part 3d". Night runs after 3d (no retrain) launched by Windows. Tests pass.
- **Plane roles step 4, part 3c: thin-air turns, the boom pass, night runs by Windows (Gameplay, 2026-11-11):** duels **15 → 16 of 25 pass** plus 1 known. **Turning needs power** (`flight.turnPower` 0.375: above the rated height the turn rate loses that share of the power lost) and **stall speed rises with height** (`flight.stallRise` 0.12 at 1200, `slowTurnSpeed` with it; in `flyingDef`, air only), both in the tuning panel and TUNING.md; plane sheet's new high-band numbers `stallSpeedHigh`, `turnRateHigh`, `slowTurnRateHigh` (Spitfire LF slow turn at 1000: 123 → 104 deg/s, P-47 76 unchanged). The flight change moved high-p38, boom-p38 and boom-p47-on-b239 to pass; the P-47 and Bf 109 still lose to the Spitfire (they fire 0.5-0.7 s a run, it hits twice as often). **Boom pass, 3 tries, all lost or neutral:** break the dive when the target turns head-on (knob `passBreak`, off by default), a run-out that climbs on the dive's speed (only acts after a broken pass or with `zoomAfterPass` 1), a snapshot as the aim crosses the nose (dropped). Trainer progress line only on a terminal. **Night runs launched by Windows** (`tools/night-start.ps1` → WMI `Win32_Process` Create, `tools/night-3c.cmd`, stamps in `notes/night-status.txt`). **Night runs** (all done by 00:06, committed a9c36af): the retrain changed one knob each for five planes (Ki-43 none; `passBreak` and `zoomAfterPass` 1 not taken); 16-seed sweep 16 of 25 plus 1 known (the P-47 and Bf 109 still lose their dives on the Spitfire); Balance Lab: P-47 v Ki-43 (+49 m) and B-239 v Ki-43 one-sided, the Ki-43 weakest again. Details: `notes/bot-roles.md` "Part 3c".
- **Plane roles step 4, part 3b: duel failures and trainer traps (Gameplay, 2026-11-11):** duels **13 → 15 of 25 pass** plus 1 known plane-number failure. **Duel heights** checked against the bands (arena ground about 50): dive duels' attackers moved into their own band (P-47, P-38 900; Bf 109 700; defender 300 under), chase duels into the diver's band; boom-p47-on-ki43 and chase-p47 now pass. **Boom climbs to its band** built as the tactic `bandClimb` (3 tries, lost: it leaves turn fights and turns away from ready passes; the climb-back is caught even high, since the run-out sinks and the Spitfire LF climbs with it): off by default. **`knownFail`** on a duel (`turn-ki43-v-spitfire`: firepower): shown KNOWN, never fails `tools/duels.mjs`, `--json` writes `gate` for the part 4 tuner. **Trainer traps** (new `tools/knob-check.mjs`, results `notes/knob-check-3b.txt`): the knobs matter but the current values are a local best and no pair wins; the traps were steps that change nothing (`minFightSpeed` 1.2, a diving style's `heightOver` under `boomHeight`, `emergencyUse` 0.5 without a dive, diving knobs on non-diving planes): fixed in `trainableFields` and the data; the trainer's record now keeps every trial. `tools/balance.mjs --resume <run>` finishes a stopped run; the trainer checkpoints after each step; the 3a run was killed with its terminal tab, not by sleep, so night runs now start detached. Details and what is left for 3c: `notes/bot-roles.md` "Part 3b".
- **Plane roles step 4, part 3a: bot role tactics (Gameplay, 2026-11-11):** **found a duel-tool bug:** `launch()` left `groundTurn` set, so no duel had ever fired a gun (all "never fired" findings were this); fixed, fair baseline (old bots, guns on) **10 of 25 → 13 of 25** after. **Roles** in `src/sim/tactics.js` (turn: Ki-43, B-239; all-rounder: Spitfire, La-5FN; boom and zoom: Bf 109, P-47, P-38): forced values the trainer never touches (boom `style` 0.5; turn `style` 0, `chaseDiver` 0) and role starting values. **Ten new trainer-searchable tactics:** climb back after a pass (`zoomAfterPass`, `extendRange`, `zoomSpeed`; the run-out lost to turning at once in 9 of 11 dive duels, so the role starts at 0), `passLead`, height band `bandMargin`, `chaseDiver`, `fightDamaged`, `finishBonus` (smoking enemies), `convergenceFire`, `emergencyUse`. Fixed rules: the attack collision look-ahead 0.6 s (the 1.8 s one broke off every diving pass before range), nose-down wingover into a dive, a diver under threat in its climb dives away instead of break-turning. Dive/chase/high duels mean −0.50 → −0.25; the Bf 109 on the Spitfire and La-5FN still lose (possibly a set-up question: inside the Spitfire LF's band). Night runs (3 rounds of retraining, then a full Balance Lab run that was killed at 840 of 1800 matches, most likely with its terminal tab, not by sleep): the retrain changed only the Bf 109 (fire range 1.15 → 1.3), none of the new fields beat the noise; **P-47 strong** (+28 m), **Ki-43 weak** (−25 m), the rest within the noise; B-239 fine (0.60 kills per life). Map of `ai.js`: `notes/ai-map.md`; tactics, results, failures and the night runs for 3b/3c: `notes/bot-roles.md`; TUNING.md and the tuning panel have the new fields. The trainer wrote the role starting values into each plane's entry in `data/bot-tactics.json`: a later `ROLE_DEFAULTS` change must edit those entries too.
- **Plane roles step 4, part 1: flight mechanics (Gameplay, 2026-11-11):** thin air (`ratedHeight` per plane from its 1943 engine, power a third down 400 above it; drag and grip thin with height, `settings.flight`, `src/sim/air.js`), ceiling 720 → 1200 (map field only; sky colours at fixed heights), a HUD height gauge with a tick at the rated height, the Spitfire is now the LF Mk IX (rated 450), `turnBleed` per plane from wing loading, a negative-g cutout for carburettor engines (`negGCutout`; carburettor bots push gently or roll and pull), emergency power per plane (`emergencyBoost`, `emergencyHeatTime`; P-47 water injection 20 s). Part 0's plane sheet flies at y 300 and adds high-band numbers; three height duels added (fail on the bot, step 3). Quick Balance Lab run: the front evened out, no plane outside the noise (P-47 was +29 m, Ki-43 −40 m). Numbers per plane, duels and the step 3 list: `notes/flight-mechanics.md`. **After the owner's test flight the negative-g cutout is switched off** (`flight.negG` false: the owner found it strange that the engine stops when the nose tips down, not just too severe; not to be tuned for now; flags kept); that uncovered a bot that comes in too high on final going round for ever, fixed (it may dive steeper while far above the slope).
- **Plane roles step 4, part 2: guns and damage (Gameplay, 2026-11-11):** **ballistics** from the real muzzle velocities (`realVelocity` in `weapons.json`; game speed 300 × (real ÷ 770)^1.5, so Hispano 365, M2 360 down to Type 99 205 and MK 108 165; drop and reach to match: M2 and Hispano reach about 540, rifle calibre 400, MK 108 250). **Wing guns** (`armament.guns[].offset` [x, y, z] from the real layout: Spitfire, P-47, B-239 wing, Ju 87, Blenheim wing) fire from the wing and their rounds meet the line of flight at the plane's `convergence` (Spitfire 180, P-47 200, B-239 and Ju 87 160, Blenheim 180); off to the side they miss a target (`damage.depthSize` 1.25): full hits from close in to about 1.5× convergence, few past 2×; nose guns fire along the line of flight from the nose. **Ammunition per plane** (`armament.guns[].ammo`, about 60% of the historical load: P-47 M2 255, B-239 cowl 120 and wing 240, Bf 110 MG 17 600, P-38 M2 300...; option `ammo` too, the Bf 109 gondola 80); no per-plane damage multiplier. **Engine vulnerability** `engineVuln` per plane (radials 0.7-0.85, liquid-cooled 1-1.2); half of an engine hit leaks in over about 20 s and settles (`damage.engineLeak`, `leakTime`; the crew stop it). **Bot aim error:** `leadError` (lead and drop misjudged, a wandering share of the flight time: slow guns miss more) and `turnError` (a turning target, seen between looks, bends away: grows with its turn and the flight time) per skill (0.25/0.15/0.07 and 0.6/0.4/0.2). All in the tuning panel (plane: engine vulnerability, convergence; Ammunition; Engine hits and wing guns; bot levels) and TUNING.md. Tests in `tests/guns-damage.test.mjs`. **Checks:** duels 14 of 22 pass (baseline 13; the duels are decided by position and barely fire, so they don't test guns; the boom-and-zoom fails are the known stall problem for step 3). Quick Balance Lab run (fighters, 4 matches a setup, 10 min, normal bots) before → after, kills per life: Spitfire 0.91 → 0.78, B-239 0.61 → 0.68, La-5FN 0.40 → 0.43, P-47 0.39 → 0.33, Bf 109 0.25 → 0.28, Ki-43 0.16 → 0.16; front push per plane now within ±10 m (before Ki-43 −27 m, "weak"); all within the noise of so short a run. Gun differences will show more once step 3 has the bots fire at convergence range. Owner test flight still to do.
- **Plane roles step 4, part 0: the set-piece duel tool (Gameplay, 2026-11-11):** `node tools/plane-sheet.mjs` (turn time, slow turn, climb, dive speed and turn, zoom, hp, firepower, measured from the flight model) and `node tools/duels.mjs [ids] [--seeds N] [--json file] [--brief]` (22 duels in `balance/duels.json`, 1v1 air-only arena, both sides of the map, expected winner and the sheet number behind it, pass/fail with a bot-or-plane-numbers guess; exit code 1 on a failed duel, the tuner's gate). Code `src/balance/duel.js`, `sheet.js`, test `tests/duels.test.mjs`. Output is cheap to read: progress only on a terminal, a counters line per duel (dives, passes, fire seconds, hits, stalls, own-fault, seconds per bot phase, how runs ended; same in `--json`). Today: **13 of 22 pass**; all nine failures point at the bot (6 boom-and-zoom dives and 2 chases of a diver lose, La-5FN v P-47 narrowly), with a plane-numbers lead for part 1 (B&Z planes have no dive-speed or zoom edge on the sheet). Findings: `notes/duels-findings.md`; baseline `balance/results/duels-baseline.json`.
- **Diving pass: aim and fire range (Gameplay, 2026-11-10):** the dive-from-height bot (style 0.5+) starts its dive 350+ units out, opens fire at 1.6x range and caps its gun lead 0.5 rad off the line of sight (`DIVE_START`, `DIVE_RANGE`, `DIVE_LEAD` in `chaseWant`; style 0 unchanged). Diving gain over turning went from about −0.08/−0.05 (P-47/Bf 109) to −0.03/0.00; Ki-43 −0.36 → −0.14. New `tools/bnz-dive.mjs`. Bots retrained: no plane picks 0.5 (only fire range moved), so step 4 forces the style. Results in `notes/boom-and-zoom-diagnosis.md`.
- **Plane roles step 3: boom and zoom viable (Gameplay, 2026-11-10):** diagnosis in `notes/boom-and-zoom-diagnosis.md` (tools `tools/bnz-duel.mjs`, `tools/bnz-trace.mjs`). Not the flight model: the trainer could not find diving from height because it needs `style` 0.5 and `heightOver` together. New `bots.boomHeight` (150, tuning panel, TUNING.md) makes style 0.5+ climb that high first. Same plane, style 0.5 vs 0, kills per life: Bf 109 0.57 vs 0.33, P-47 0.45 vs 0.54, P-38 0.42 vs 0.62 (before, the best the trainer could reach: 0.0-0.07). Pure style 1 still loses. **Retrained 2026-11-10** (3 rounds, 14 208 arena matches, 25 min on 16 threads): **no plane picked style 0.5**; only the P-47's firing range moved (1.15 → 1.3). Against the whole mix of six planes, one step to style 0.5 did not beat the noise, though it wins same-plane duels for the Bf 109. Quick run after it (`balance/results/2026-11-10-17-14-26`), compared with `2026-11-08-22-32-51`: no front push changed beyond the noise (P-47 +35 → +37 m, strong; Ki-43 -33 → -28 m, weak); kills per life Spitfire 0.88 → 1.06, P-47 0.31 → 0.42, Bf 109 0.22 → 0.29, Ki-43 0.21 → 0.18 (the old run still had the bomb presets, so tank kills are not comparable). So the style check in step 4 would fail today: the auto-tuner has to make diving pay for the B&Z planes.
- **Plane roles step 2: the loadout system (Gameplay, 2026-11-09):** each plane's `loadoutPresets` cut to two, **Air-to-air** (clean, first, so the player's default) and **Ground attack** (the heaviest load of the role sheet, equal to `loadout`); the B-239 has only Air-to-air, the Ju 87 only Ground attack (Heavy, `groundOnly: true`). Each plane has an `airRole` in `data/planes.json` (a label so far; TUNING.md). Bots take Air-to-air (`botLoadout` in `src/sim/weapons.js`, applied in `addPlane` and on a seat swap; the Stuka keeps its bombs), so Balance Lab matches are air-to-air by themselves. Tests updated (preset counts, the bomb-run test arms its bot, the ace test moved to seeds 16-31 after the old ones fell on noise). Not done: weight cost, bomb drag, jettison, role tactics (steps 3 and 5).
- **Bot training (Gameplay, 2026-11-08):** built as in the Decisions entry. **1) Own-fault deaths:** a dead-ahead
  tie-break bug in `closeCall` sent a plane facing left up into the other; a low plane now holds level instead of both
  climbing; pull-outs take the nose's side (after a knock the old side meant turning through straight down). Balance Lab
  quick run, same seeds: collision deaths 1865 → 1152, crashes 1800 → 1535 (own-fault share of deaths 26% → 20%), front
  balance unchanged. Tried and reverted: re-picking an emergency field and a longer approach check (more crashes). Most
  crashes left are burning planes' field landings (tanks driving onto the field, trees). **2) Tactics:**
  `data/bot-tactics.json` (`src/sim/tactics.js`, read in `chaseWant`): style (turn-fight, dive from above, boom and zoom),
  height over the enemy, lowest fight speed, break off, firing range, throttle in turns; defaults fly exactly as before;
  tuning panel Bots → Tactics per plane; TUNING.md "Bot tactics". Pure boom and zoom is weak against bots (kills per
  life 0.05-0.12 against 0.3-0.9). **3) Arena:** `runMatch(..., { arena: true })`, no army, flak or MG nests; a 6-minute
  2v2 takes about 1.5 s per core. **4) Trainer:** `src/balance/search.js` (shared with the planned auto-tuner),
  `src/balance/trainer.js`, `node tools/train-bots.mjs` (`--restore`, `--dry`), Balance Lab Train bots + Restore,
  training report under Results; the dev server now saves hyphenated data files. **First training** (3 rounds, 14 400
  matches, about an hour on 16 threads): only firing range 1 → 1.15 won, for the Spitfire, P-47 and B-239; every other
  tactic stayed within the noise. Quick run after it: no plane's front push changed beyond the noise; kills per life
  P-47 0.26 → 0.31, B-239 0.91 → 0.98, others about the same. So with these bots turn rate still decides; the next lever
  is plane data (Balance Lab stage 2) or richer tactics. Runs: `balance/results/2026-11-08-19-22-57` (before),
  `-step1-safety-` (after step 1), `-21-27-55-train-bots`, `-22-32-51` (after training). Tests `tests/bot-training.test.mjs`.
- **Balance Lab stage 1 (Gameplay, 2026-11-08):** `balance-lab.html` + `src/ui/balance-lab.js` (Run / Results /
  Scenarios tabs, Web Workers on all threads or half, a queue, progress with time left, cancel keeps the matches done,
  compare two runs) and `node tools/balance.mjs <scenario> [--full | --matchup a,b] [--half]`, both on the same runner
  (`src/balance/runner.js`, `plan.js`, `analyse.js`) and giving the same numbers (checked match for match). Scenario
  `balance/scenarios/fighters.json` (6 fighters, 36 setups); runs saved in `balance/results/` (the dev server's
  `/api/balance` and PUT). No sim change: stats come from `world.events` and the world each tick; the front is halfway
  between each side's most forward tank or infantry squad (a side with none out counts as at its depot), reported in
  metres from the middle. A match's push is the mean front over the match; noise is the larger of the matchup's own
  spread and the same-plane baselines' (root mean square), flagged beyond 2 standard errors with at least 3 matches.
  **Measured:** a 20-minute match with 8 bots takes about 28 s on one thread (the ground war dominates); 16 threads on
  the 8-core Ryzen run about 7× as fast, so quick (10 per setup, 360 matches) takes about 25 min and full (50, 1800)
  about 2 h; one matchup (30 per setup, 120) about 8 min (first quick run: 24 min). **First quick run**
  (`balance/results/2026-11-08-19-22-57-fighters-quick.json`): noise about 42 m a match; P-47D (+20 m ± 12) and
  Spitfire (+14 ± 11) flagged strong, Ki-43-II (−26 ± 11) weak; one-sided: Spitfire v Ki-43 (+44 ± 25, Spitfire 1.14
  kills per life against 0.15) and P-47D v Ki-43 (+34 ± 29). No side reached an enemy depot in any match. A full run
  should confirm before tuning. Restart a running `tools/serve.mjs` to get the Lab's endpoints.
- **Bomb rebalance (Planes, 2026-11-08):** bombs named by weight (`bomb_50/100/113/227/250/500`, FAB-100 and Army 100 merged); blast radius, damage and crater scale with weight (TUNING.md). Loads per plane: Spitfire 227 + 2×113 (centre crutch + wing rack), P-47D 227 + 2×227 (maxLoad 690), Mosquito 4 bay + 2 rack ×113 (maxLoad 700), Ki-45 2×250, Ki-43 2×50, La-5FN wing rack 2×100; presets named in kg; wing pairs are `rack` hardpoints and drop together. Tanks take `bombFactor` 0.6 of a bomb's blast (tank shells not cut), so a fighter's 227/250 kg direct hit no longer kills a tank, the Stuka's 500 kg still does.
- **A tank for each nation (Gameplay, 2026-11-08):** each side drives its nation's Outline Lab tank (`tank.sprites` in `data/ground.json`: Panzer IV H, T-34/76, Churchill, M4A1, Chi-Ha, BT-42; countryside: Panzer against Churchill). Owner's call: **one shared set of numbers**, only the size differs: `tank.sizes` holds each type's real length and height (heights from memory, check against the sheets), and `makeGroundObject` in `src/sim/ground.js` sets `obj.model`, `obj.width` and `obj.height` (hit box, column spacing, bot skyline). The loader loads all six layer sets; `drawVehicle` draws `obj.model`. Seen in play muted: all six draw with their own gun and crew points. `tests/tank-types.test.mjs`. **Not done:** tanks all use one engine sound (`defaultTankBuild` in `soundscape.js`), not the Sound Lab vehicle entry per type.
- **Milestone 8 step 1: the pace of the ground forces, infantry in trucks (Gameplay, 2026-11-08):** tanks 5 → 12 u/s
  (`creepSpeed` 0.3 → 0.15 so the creep stays about as slow), waves every 60 s from 10 s, two squads of six per wave, each
  in its own truck (new `truck` in `data/ground.json`, speed 20; the nation's Outline Lab truck by `sprites`: Opel Blitz,
  ZIS-5, Bedford and so on, painted in `tankPaint`). About one truck in four (`waves.openTrucks` 0.25, rolled per
  truck) has no tarp: its men show on the benches and bullets striking it can hit them (`openHit`); blasts hurt them
  fully, under a tarp half (`tarpShield`). A truck behind a slower unit keeps its pace; it stops and unloads at an enemy
  within `dismountRange` 300, after `holdDismount` 2 s stuck, or below `hurtDismount` half health; men climb out at the
  tailgate one every 0.5 s, walk to their places and march on; the empty truck drives home. Knocked out loaded, each man
  dies with `passengerLoss` 0.6, the rest jump clear. Engineers off (`waves.engineers` 0; the new map has no river; their
  code stays). Bots strafe loaded trucks. Trucks use the tank engine sound for now. On the countryside map the first
  columns now meet at about 2.5 minutes (was about 5). Tuning panel: Tank waves, Ground objects → Truck; TUNING.md
  "Trucks". Tests: `tests/trucks.test.mjs`, trucks in `tests/net.test.mjs`.
- **Truck outlines in the Lab: six trucks (Planes, 2026-11-08, stop 3):** Opel Blitz, Bedford QLD, GMC CCKW (white star on the door), ZIS-5, Isuzu Type 94 and Ford V3000S, all traced by the owner over their sheets, sprites built. Extras added on the owner's requests: a draggable windshield / glass part, headlights (lit at night later), a timber cargo bed option (`bed.wood`) and off-colour tarps (`tarp.kind`). Notes on the Opel (the first truck): `data/outlines/opel-blitz.json` (`vehicle: 'truck'`, a first outline read off the sheet by eye: the owner traces it in the Lab, then Build sprites again). Parts: cab with bonnet (`fuselage`, plus `cab` boxes for window, door, louvres), `bed` (stakes), `tarp`, `wheels` with any number of axles (`axles` z and half width), bumps, `passenger` dots, one `exit` dot, `cover` open/tarp/closed (switch at the top of the Lab). Build sprites writes `opel-blitz.png` (open), `-tarp`, `-closed`, `-tarpcloth` (4 frames of the loose tarp), `-tarpdown` (crumpled) and the json with wheels, passenger and exit pixels. Not in the game yet (truck and infantry logic is its own Gameplay item). Details: `notes/outline-lab.md` "Ground vehicles: trucks".
- **Tank outlines in the Lab and the Panzer in the game (Planes, 2026-11-08):** ground vehicles in the Outline Lab (side view only; hull, turret and gun as stations, track loop, wheels, bumps, one crew dot; `notes/outline-lab.md` "Ground vehicles"). Six tanks have outlines and built layered sprites, each with its nation's marking and colours: `panzer4h`, `m4a1`, `t34-76`, `churchill` (Mk III sheet), `chiha` (Type 97 sheet), `bt42`. Lab: picker grouped like the hangar (role headings, Tanks, Trucks, by nation), a move handle in the middle of every part in side and plan view, spread N road wheels evenly, a side plate as a mirrored bump with the hull's shading and seams, surface `shade`, bright red errors. Model: running-gear animation, bogie suspension (off with `tracks.suspension: false`), the hull inside the track loop in shadow, panel detail, marking shapes (`cross`, `star`, `redstar`, `disc`, `hakaristi`), `tankPaint` per nation. Game: `drawVehicle` in `renderer.js` (tracks by distance driven, gun about its pivot, commander or MG gunner from `tank.crew`, burnt wreck with the turret knocked crooked); the tank def has `layers` and `spriteScale` 1.5. **Not done:** the game still has one tank type (the Panzer for every side); the other five are built but not drawn in play; the Churchill, Chi-Ha and BT-42 sprites are unseen in the game. Tests: `tests/vehicles.test.mjs`.
- **Bot names really random (Gameplay, 2026-11-08):** the pick hashed the plane id with the map's fixed seed, so the same bots got the same names every game. `botName` (`src/sim/world.js`) now hashes the per-match seed (`world.seed`, fresh each game from `main.js`; tests keep a fixed one). `world.rng` still untouched. 302 tests pass; not watched in play.
- **Engine cut-out sound (Sound, 2026-11-08):** a **Cut-out** slot beside Start-up on each engine page in the Sound Lab (`recordings[build].cutout = { files, gain }`, copied by "Give this engine its own sound" and "Copy clips from"), played by `cutOut()` in `src/audio/engine-synth.js` on `engineOut`, `engineFire` and `engineSeized`; with no recording a synthesized bang and two coughs. Slot count +1, warning when synth is off and no clip, "Engine cut" button in Test Flight. The Test Flight **Engine cut** button now dies as the game does (no load, all cylinders missing, revs falling to a windmilling propeller; Start-up restarts), and a dead engine silences the recorded engine clips too (they droned at windmill rpm; `createClips`). The owner's recording `radial-cutout-01.wav` ("Radial Dies") is on the inline and radial builds; its licence is not ticked yet. Not checked by ear by me; a dead engine still leaves the synth's prop wash (see the backlog item on the propeller sound system).
- **Bots wait at game start (Gameplay, 2026-11-08):** in `stepHangarExit` (`src/sim/plane.js`) a bot's plane stays in the hangar until `START_BOT_DELAY` (3 s of game time, `world.tick * dt`) has passed, so the human pilot gets out first. Game start only: later respawns are unchanged. 298 tests pass; no new test, not watched in play.
- **Emergency power (Gameplay, 2026-11-08):** built from the Decisions entry. `src/sim/emergency.js` (toggle on the press of `E`; bombs moved to `Q` (owner's call, same day); heat; wear as plain `engineDamage`, so the existing servicing repairs it), the boost and max rpm in `updateEngine` (`src/sim/plane.js`), `settings.emergency` in the tuning panel and `TUNING.md`, dark smoke trail for everyone (`emitEffects`), HUD warning and help line, bots use it only to break away or limp home (`bots.emergencyWear`, `emergencyRange`). `tests/emergency.test.mjs`; all 298 tests pass. Not flown in the browser (game loads without errors); smoke trail, HUD line and feel need a look. Full heat seizes the engine (owner, 2026-11-08): it stops with extra damage and restarts by itself once cool (`heatStopped` in `src/sim/emergency.js`; HUD "ENGINE SEIZED"; sound misfires from 85% heat); TEMP meter on the HUD; wear raised so 5 s costs about 15%. Left: sound (the `emergency` input in the Sound Lab is not wired to the game: the sim sends max rpm and full load, which the engine voice follows), fuel burn is unchanged.
- **Tank crew behaviour (Gameplay, 2026-11-08):** sim side only. `stepCrew` in `src/sim/army.js` sets `tank.crew` to `in` (ground combat: fighting, has shot, or an enemy in main-gun reach, held `combatHold` s), `gunner` (roof MG fired at a plane, held `gunnerHold` s) or `out` (commander); event `tankCrew {id, x, state}` on a change. While `in`, `pickTarget` in `src/sim/defences.js` skips planes for the tank (coax and roof MG), soldiers still get shot. New values in `data/ground.json`, tuning panel, TUNING.md; `tests/tank-crew.test.mjs`. **Still to do:** drawing the three sprites and the `tankcrew` dot wait for the Lab session (tank outline); then the renderer reads `crew`. Open point from the Decisions entry kept: only the machine gun counts, not the main gun.
- **FPS counter (UI, 2026-11-08):** `FPS` read-out above `SPD` in the HUD (`fpsNow` in `src/render/hud.js`, frames counted over 500 ms). Seen at 67 in the hangar screen; not checked in flight. Removal is a backlog item for 1.0.
- **Bot take-off direction (Gameplay, 2026-11-08):** planes queued out of the hangar stand 50-130 units down the runway, which failed the bot's `need` check (runway width - 60), so they taxied back to the far end and turned round. `need` in `groundCommand` (`src/sim/ai.js`) now also subtracts the hangar queue (`queueSize * slotGap`). Checked headless with three bots from one hangar, all take off towards the enemy; 284 tests pass. No regression test added.
- **Ground rules reset (Gameplay, 2026-11-08):** built from the Decisions entry of the same name. Terrain: `crater()` in `src/sim/terrain.js` keeps the original heights in a closure and lowers a column only to its own bowl below them (`min(current, original - bowl)`), so the deepest single crater wins; the rim obeys the same rule on undug ground. Runways: `digCrater` (`src/sim/runway.js`, now 12 lines) does nothing on a runway; removed the open/damaged/closed states, crater filling, runway events and messages, `runwayNeeded`, the `runway` settings block, the HUD RWY lamp and waiting messages, the spawn wait (`p.waiting`); a plane starts `SPAWN_INSET` into the runway, bots take off from the far end (`need` = runway width - 60). Scoring: removed `plane.score`, `award()`, `points` in `ground.json`, the +N in messages and SCORE in the HUD (KILLS and LOST stay). Hangar and ground crew untouched. Tests: `tests/crater-cap.test.mjs` is new, `tests/runway.test.mjs` deleted, others edited; 284 pass. **Stutter:** not measured in the browser (the pane was hidden, so no frames ran). Counted instead in Node: a 20 s bombing run over 10 spots repainted terrain chunks 259 times before and 53 times now (only while the scorch is still building), and the ground bottomed out at the 4-unit floor before and at 51 now. Owner to check by eye on the 120 Hz screen; if it still stutters, repaint only the changed columns and keep spare rows so the canvas does not resize.
- **FPS dropped again (Gameplay, 2026-11-07):** owner saw about 50 fps on the runway, 60-70 in clear air and 25-40 in a dogfight on a 120 Hz screen. Headless sim with 8 bots costs about 0.25 ms a tick and the pane showed about 2 ms CPU a frame, so the game was not the limit; the fps came back to a steady 120 on its own. Cause (owner is quite sure): other sessions running the game in browser panes at the same time, competing for the GPU. No code changed. If it returns, close other panes first, then send F3 numbers from a fight (`rollbuild /s`, `cacheclr /s`, ms per part). Untested idea: roll frames are rotated on demand (about 0.8 ms each), so a fight with many planes rolling could build several in one frame; pre-build if `rollbuild` is high.
- **Nametag hop in runway turns (UI, 2026-11-07):** the name was pinned to `p.x`, which the sim moves by two wheel offsets at the end of a ground turn, and switched between tilted and untilted angle at the turn's ends. `drawPlaneName` (`src/render/renderer.js`) now keeps the tilt and slides the name across with the turn to the mirrored position. Owner: good enough. Rolls, loops and map-edge turns were not checked.
- **Ground crew bars (Gameplay, 2026-11-07):** the service bars showed absolute hp and fuel, so they began wherever the damage or tank level was. Each job's bar now runs 0 to 1 over that job (`serviceProgress`, `s.span` in `src/sim/airfield.js`; `tests/servicebar.test.mjs`). A sim trace showed tasks already run strictly one after another and crew sounds follow each job; no sound or order fault found, so none changed (owner may report a specific moment later).
- **Hangar exit sprite glitch (Planes, 2026-11-07):** the flash at the end of the roll-out was the pilot name jumping from below the plane to above it for one frame. `writePoses` (`src/render/interpolate.js`) snapped x and angle at the turn-end flip but still blended `rollAngle`, so `drawPlaneName` saw a half-turned plane; `rollAngle` now snaps too. Owner confirmed it gone on screen. (A prop-disc fade tried first did nothing and was reverted.)
- **Names easier to read (UI, 2026-11-07):** plane and soldier names (`drawPlaneName`, `drawManName` in `src/render/renderer.js`) now have a dark outline round the letters (`nameText`), a bolder 12 px font and brighter colours (friendly cream `#ece3b4`, enemy salmon `#f5a08a` (the first red was too dark to read)). Checked against sky, grass and earth backgrounds; not yet seen on a plane in play.
- **Outline Lab: gunner and pilot dots (Planes, 2026-11-07):** `points` list in the outline files, one helper draws crew, barrel and mount (`open`/`box`/`dome`) for every plane; Lab part Crew and guns with a draggable arc wedge; Save writes turret offset and arc into planes.json; gunner offsets of the Bf 110, Ki-45, Blenheim and Ju 87 synced to their dots. See Decisions and `notes/outline-lab.md`; more dot options are in the backlog.
- **Take-off from dirt, uphill (Gameplay, 2026-11-07):** off the runway every plane now has to climb a 3° (0.05 rad) grass slope as well as flat grass. `stepGround` (`src/sim/plane.js`) eases grass friction per plane just enough to keep that slope climbable (`GRASS_SLOPE`, `GRASS_TAKEOFF_MARGIN` now 1.08), and `groundThrust` went up for the P-47D (0.45 to 0.50), Bf 239 (0.45 to 0.49), Bf 110, Pe-3 and Blenheim (0.48 to 0.54) and Ki-45 (0.48 to 0.53), which also shortens their runway roll. Before, those could not take off on 2 to 3° uphill grass (Blenheim 1.7°). A fully loaded Blenheim or Ju 87 has no spare thrust, so grass costs them nothing. Steep hills still stop a plane (the stranded recovery puts it back at an airfield). `tests/grass-takeoff.test.mjs` now has a slope case for every plane. Not looked at in the browser.
- **Camera pans during a ground turn (Gameplay, 2026-11-07):** `updateCamera` in `src/render/renderer.js` now drives the look-ahead (`cam.leadX`) and the view position by the turn's progress (`focus.groundTurn`, smoothstep): it starts moving with the turn, swings to the new facing and follows the pivot to where the plane will stand (the sim moves it two wheel offsets when the turn ends), so nothing jumps at the end. Hangar exit turns use it too. Measured by logging `cam.x` per frame (Bf 109): steps at most 5 units, none at the flip; clamps at the map edge. Not judged by eye; the speed follows `groundTurnTime`. No new tuning values.
- **Empty-gun click fixed (Sound, Gameplay, 2026-11-07):** the dry click played as soon as any one gun ran dry (`updateWeapons` in `src/sim/weapons.js` clicked per gun); now it plays once per trigger press only when every pilot gun is empty. Test in `tests/guns.test.mjs`. Turret guns do not count.
- **Hangar: double click a plane card = pick and START ENGINE (UI, 2026-11-07):** in `src/ui/hangar-view.js` a second click on the same card within 400 ms calls `h.close` after `pickPlane` (timed by hand, since picking redraws the cards and the browser's `dblclick` would miss). Only where the view has a close/start action. Tests pass (270); not tried by eye in the browser.
- **Ground-turn glitch frame fixed (Planes, 2026-11-07):** at the end of a turn on the ground the sim flips the plane at once (moved two wheel offsets, angle +180 degrees), but drawing blends the last two ticks and only the map-edge turn told it about a flip, so one drawn frame showed the plane half-shifted and tilted. `stepGroundTurn` now bumps `edgeFlip` too (all planes, hangar exit included); test in `tests/interpolate.test.mjs`. Not yet checked by eye in play. The camera jerk at the flip is fixed (see *Camera pans during a ground turn*).
- **Edge turn no longer tilts the plane (Planes, 2026-11-07):** the `edge` frame row is baked tail-down (same pose as the ground turn), so the level plane popped nose-up when the swing started and back at the end. `drawPlaneDetail` in `src/render/renderer.js` now takes `wheelGeometry(def).tailDown` back out of the rotation for that row, full at both ends and fading to nothing tail-on mid-swing (`cos^2(pi*edgeTurn)`; sign flips for facing left and for upside down). Not yet checked by eye in play; if a case looks wrong the signs are the suspect. Cleaner alternative if it doesn't: build the `edge` row with pitch 0 in `tools/make-sprites.mjs` and rebuild the sprites.
- **Bf 109 F-4 removed (Planes, 2026-11-07):** `bf109` is gone from `data/planes.json`, its outline, sprites, `data/sound.json` vehicle entry (the id was only the plane itself; the `db601e` engine data stays as real-engine reference), the Outline Lab lists, `BUILDERS` and the model function. The Stuka already drew from its own `ju87` function; only its Lab template `tmpl` moved to `bf109g6`, and its sprites were rebuilt (side view identical, the sheet now also has the newer `edge` row). Tests use `bf109g6` (the plane-swap test in bailout swaps to `bf110`); 267 pass. Notes lines updated; hangar research notes keep the F-4 facts as history.
- **Stuck bomb whistle fixed (Sound, 2026-11-07):** a friend's video had a steady ~2.3 kHz tone that never stopped (through death and plane switches). It matches the recorded bomb whistle (`trench-whistle-01.mp3`, tone lines 130 Hz apart, played ×1.19 and Doppler-scaled): a whistle was stopped only by the `bombExplode` event, so a missed event left it sounding for ever at its last pitch. `stopGone` in `src/audio/soundscape.js` now takes an `exists` check and sweeps whistles (against `bombsInFlight`) and crew sounds as well (fires and scrapes already had it). New `tests/soundscape-loops.test.mjs` (fake audio context). Not heard in play; why the event was missed is unknown (online play is the first suspect). The 6-7 Hz low rumble in the same clip is probably the engine synth, not looked into.
- **Bot plane choice (Gameplay, 2026-11-07):** bots no longer spawn the same planes every match (the world rng was seeded from the map's fixed seed; `createWorld` takes a `seed`, the game passes a random one, tests keep the fixed one). Bots with no plane chosen in setup pick by role weights 75% fighter / 20% heavy fighter / 5% dive bomber (`bots.mixFighter/mixHeavy/mixDiveBomber`, the Mosquito is not in the mix) and swap to a newly picked plane after `switchMin`..`switchMax` (2 to 4) deaths (`stepBotSwitch` in `src/sim/world.js`). Bots on a plane chosen in setup keep it. Numbers to review: see the backlog. Not watched in a live match.
- **Bombing controls and bomb sight (Gameplay, 2026-11-08):** `Q` (`bomb`) drops a bomb; right mouse (`bombView`) held looks down (`camera.bombLookRange`, 0.5) and, while held, the guns key (left mouse, Space) drops bombs instead of firing. The gunsight is hidden in bomb view; the bomb sight is the player's own sight (same options) at a fixed `camera.bombSightRange` from the plane, at an **angle gauge** (`bombDepression` in `src/sim/weapons.js`: angle to where a bomb released now lands, from speed, dive angle and height over level ground), eased by `camera.bombSightSpeed`. It shows the angle only, nothing with no bombs left or upside down. A bomb released upside down (`!isUpright`) explodes at the plane and kills it (owner: no outrunning it); bots never drop inverted. `tests/bomb-inverted.test.mjs`; 302 tests pass. Not flown: sight feel, the angle's smoothness and the inverted kill in play, and whether the saved key bindings migrate. Replaces the 2026-11-06 hold-and-release bomb view.
- **Bomb view turns off the dogfight camera (Gameplay, 2026-11-08):** while `bombView` is held the fight framing eases out (at `fightBlend`) and back in on release if the fight is still on. 347 tests pass. Not flown.
- **Engine rpm checked against references (Sound, 2026-11-06):** idle, cruise, max and gear checked for every plane engine (Wikipedia, airpages.ru, Grace's Guide, Warbirds Resource Group, the Smithsonian). Corrected: He 177 gear 0.413, Pe-8 gear 0.5625 (bomber ASh-82FN 9:16), Bf 109 F-4 cruise 2300, G4M1 max 2450, B-239 max 2200. Idle was found for one engine only (AM-38F, 450); all others are estimated as 0.20 × max rpm and tagged `idleSource: 'estimated'` in `data/planes.json` / `data/sound.json`. Engines ticked checked in the Lab: DB 605A, DB 610, V-1710, AM-38F, R-1820, ASh-82FN, M-105, Merlin 61. Still unverified: Ha-115 (no data found), gear ratios of Ha-102, Kinsei 54, Kasei 11, DB 601E and the Merlin 61 (0.42 or 0.477 conflict). The Lab's Test Flight throttle slider now matches the sim (idle to cruise rpm, shown beside it) and has an Emergency power switch (max rpm, full load).
- **Sound Design Test Flight shows the rpm (Sound, 2026-11-06):** the number of revolutions per minute the throttle gives on the chosen engine is drawn to the right of the Throttle slider and follows the vehicle pick (`testSlider` in `src/ui/sound-lab.js`).
- **Sound Lab Sounds-tab Play plays the clips (Sound, 2026-11-06):** the Play button on an engine build page (and the tank build page and the Mix tab's explosion-over-engine test) made the engine voice without the sound's recording id, so only the synth played; it now passes `build:<id>`, so the recorded clips and start-up play like in Test Flight and the game. Fix in `src/ui/sound-lab.js`.
- **Friendly fire on by default, own bombs hurt own plane (Gameplay, 2026-11-06):** `friendlyFire` now defaults to true (`data/settings.json`, `DEFAULT_RULES` in `src/sim/world.js`). A bomb striking a plane now follows the friendly-fire rule, and with it on can hit the plane that dropped it once `BOMB_SAFE_TIME` (0.6 s, `src/sim/weapons.js`) has passed (its blast already hurt the owner). Tests that relied on the old default set `friendlyFire: false` explicitly; new test in `tests/weapons.test.mjs`. Not tried in play; bots will now hit their own side too, so watch how that feels.
- **Crew push-out matches push-in (Planes, 2026-11-06):** push-out uses `parkPushSpeed` (now 30, in and out) and `parkInTime`; hangar `exitSpeed` and `outTime` removed. Crew now follow shoved planes too (`shove` phase) until they stop. Hangar `doorTime` 1.2 -> 0.8.
- **Hangar queue: players first (Gameplay, 2026-11-06):** `canLeaveHangar` in `src/sim/plane.js` now lets a human pilot's waiting plane leave before any bot's on its team, whatever the arrival order; planes of the same kind still go first come, first out. Tests pass; no new test, not tried in play.
- **Hangar screen simplified (UI, 2026-11-06):** loadout editing is switched off for now (`LOADOUT_EDITING = false` in `src/ui/hangar-logic.js`; the bombs, guns, presets and effect code stays and comes back with `true`): every plane gets its standard load (default preset, standard guns, full ammunition), saved loads are ignored, and the screen shows the plane picture large with its standard load listed. A big centred pulsing START ENGINE button (was ROLL OUT) is where the engine starts. The look follows the menus (bold Courier, 2 px olive borders, hard shadows, pixelated sprites), the same in `hangar.html` and the in-game panel (`HANGAR_STYLE` in `src/ui/hangar-view.js`). Not true pixel-rendering of the text: that would need the panel drawn on a low-resolution canvas; say if the owner wants it.
- **Cold engine, and the hangar after death (Gameplay, 2026-11-06):** **(changed later the same day: a pilot's plane starts its engine when they press START ENGINE in the hangar panel, which replaced ROLL OUT; the crew then push it out with the engine running; bots and any plane never released still start after the turn; the crew push sound tried in between was removed again)** a plane inside the hangar has its engine off (`placeInHangar` sets `engineRunning` false; the sound is silent, no starter inside); `startEngine` in `src/sim/plane.js` starts it when the plane has been pushed out and has finished its turn (event `engineStart`, so the starter and the catching engine are heard on the runway; also when the hangar was shelled meanwhile). A human pilot who died no longer respawns straight out: after the respawn delay the new plane waits behind the shut doors (`p.hold`, `p.holdNew` = fresh plane, so the panel opens at once instead of waiting for the doors) and ROLL OUT lets it out; bots still roll out by themselves. The start of a game uses the same hold. Tests in `tests/ground-handling.test.mjs`; in the browser I checked the start flow and the panel opening at once, but not a real death (the B key did not fire from the test tool).
- **Start flow: planes only in the hangar (UI/Gameplay, 2026-11-06):** the sides screen no longer has BOTS FLY or YOUR PLANE (`src/ui/setup.js`). Bots fly a random named plane each (`setBots` in `src/sim/world.js` with `defId` null, drawn from `world.rng`; `?plane=` / `?enemy=` in the address still fix a side's bots for testing; to be tuned later). START ENGINE starts the game with every human plane held behind the shut hangar doors (`p.hold`, as when parked in) and the hangar panel opens by itself to pick the first plane; ROLL OUT lets it out. Checked in the browser (single player); online guests use the same hold, not tried.
- **Hangar equipment, stage 2: the new hangar layout (UI, 2026-11-06, `notes/hangar-build-plan.md`):** one shared module `src/ui/hangar-view.js` draws the hangar for both `hangar.html` and the in-game panel (`hangar-panel.js`), so they cannot drift: ~820 px wide, left list of all planes (sprite + name, grouped by role, sorted by nation), right column with PRESETS (bombs and guns together; a preset may carry `guns`, default the standard fit), BOMBS and GUNS sections (weapon, count and ammunition 100/75/50/25 % per mount; any gun can be taken off, `(none)`), ENGINE hidden (no data yet), footer pinned with the weight bar, effect lines and a firepower line ("-2 guns: lighter, less firepower"). The gun choice now goes through `on.choose({defId, loadout, guns})` to `changeSeat` and online (`{t:'seat', guns}`), and is saved per plane in `flak-hangar` (`writeSaved`/`sanitizeChoice`, new `gunChoiceFor`, `standardGuns`, `groupPlanes` in `hangar-logic.js`). Checked in the browser: page and panel draw, gun removal and count changes reach `choose`; the sim end of `changeSeat` guns is covered by stage 1 tests. Not checked by hand: a full online round trip and a real roll-out swap with changed guns.
- **Hangar equipment, stage 1: guns with weight, gun choice, pods (Planes, 2026-11-06, `notes/hangar-build-plan.md`):** sim and data only, no hangar UI yet. Every gun has `weight` and `roundKg` (guesses flagged in TUNING.md). The weight model counts guns and ammunition: zero point is the clean plane with standard guns and full ammunition (flies exactly as before), `equipKg` can be negative, full load is `maxLoad` or `weight.refShare` x `emptyWeight`, a negative fraction is a bonus capped by `weight.lightMax` (0.5); ammunition spent in a fight lightens the plane too. Gun mounts in `planes.json` (`armament.guns` entries have an `id` and `options`; Bf 109 G-6 hub MK 108, G-6 R6/R4 and F-4 R1 gondolas as empty mounts with `mountKg` and `drag`, Spitfire wing types, Bf 110 MK 108 nose). The pilot's choice is `p.gunChoice` (`[{mount, weapon, count, ammo}]`, null = standard, `[]` = no guns): `validateGuns`/`setGuns` in `src/sim/weapons.js`, locked outside the hangar doors, through `changeSeat` (`guns`), the seat message, snapshots and `hangar-logic.js` helpers (`gunRows`, `buildGuns`, effect lines for lighter and top speed). Tests: `tests/guns.test.mjs`, `tests/net.test.mjs`. **Next:** stage 2, the hangar UI (sections, presets over bombs and guns); `hangar.html` and the panel do not send `guns` yet.
- **Park-in (Gameplay, 2026-11-06, build step 4 of the Hangar decision):** H on the ground at standstill on your own airfield (`parkInBlocker` in `src/sim/plane.js`; the command rides as `cmd.hangar = 'call'`, so it works online) calls the crew: those servicing you take over, the missing men walk out (`sendParkCrew`, `src/sim/airfield.js`), push the plane to the door (`p.park` phases call, roll, turn, in), the turn into the hangar uses the `turn` row's middle frame (tail-on, nose away; checked on all 10 sheets, 13 frames each), it shrinks into the dark (the roll-out reversed), is serviced at once, doors close and the hangar panel opens by itself. `p.hold` keeps it inside until the panel is closed (ROLL OUT button or H), sent as `cmd.hangar = 'out'`; then it rolls out as usual (HUD says LOADING while held; a swap keeps the hold). Wait grows with distance (crew walk `crewWalkSpeed` + push `parkPushSpeed`, tunables `parkPushSpeed` and `parkInTime` in settings.json, TUNING.md and the tuning panel). Throttle open cancels the call (until the turn). Refusals in `hangar-messages.js` now by reason (air, moving, field, busy, no hangar). Tests: `tests/park.test.mjs`, net snapshot in `tests/net.test.mjs`.
- **In-game hangar panel (UI, 2026-11-06, build step 3 of the Hangar decision):** `src/ui/hangar-panel.js` (DOM over the game, all styling in its `STYLE`; rules shared with `hangar.html` via `hangar-logic.js`). While your plane is down or behind the hangar doors a compact strip shows plane and load with the key hint; **H** (bindable action `hangar`; help moved to **F1**; a saved binding that clashed is reset) or a click opens the panel: plane picker (prev/next arrows or the list, nation filter), presets (keys 1-4), per-hardpoint rows, weight bar and effect words. Choices go through `askSeat`/`changeSeat` (host or single player directly, guests by the seat message), so online works as before. Esc closes the panel first. The load saved for a plane (localStorage `flak-hangar`) goes on automatically at each new wait. New in the sim: `changeSeat` on a plane still behind the doors swaps it without a wreck and restarts the roll-out (`spawnAtAirfield(.., true)`). Once pushed out the panel says TOO LATE (roll-back animation = step 4, not built). H when the panel cannot open shows a snarky refusal (`src/ui/hangar-messages.js`). The Esc setup table no longer has YOUR PLANE in the game (still on the title setup). Not done: opening by itself on death (the strip appears instead), the panel does not remember the last *plane* across games (the title setup's plane rules). Tests in `tests/hangar.test.mjs`.
- **Hangar page (UI, 2026-11-06, build step 2 of the Hangar decision):** `hangar.html` + `src/ui/hangar.js` (grim lab style): plane strip with painted side sprites and a nation filter, preset buttons from `loadoutPresets`, one row per hardpoint (bombs up to `maxKg`, count up to the default's count), weight bar against `maxLoad`, and the effect in words with before/after numbers read from the sim's own `flyingDef`. Rules sit in `src/ui/hangar-logic.js` (pure, `tests/hangar.test.mjs`): everything goes through `validateLoadout`, a load over `maxLoad` is trimmed (other rows first), planes without hardpoints send `loadout: null`. The choice `{defId, loadout}` (what `changeSeat` and the seat message take) is saved per plane in localStorage with the last plane, and exposed as `window.hangarChoice` and a `hangar-choice` event. Not wired into the game, roll-out panel or Esc menu yet (step 3).
- **Tyre chirp on touchdown (Sound, 2026-11-06):** own Lab slot `sfx:tireScreech` ("Tyre chirp", right under Touchdown, files go in `impacts/`) with a synth fallback `sfx.tireScreech`; plays with Touchdown on `touchdown` events above speed 25 and on non-plop `hardLanding` events, only when `runwayAt(world, e.x)` (tarmac, not grass or dirt); louder and longer with speed. Needs the owner's ear, then a tick; no recording yet.
- **Hangar loadout in the sim and online (Planes, 2026-11-06, build step 1 of the Hangar decision):** `loadoutPresets` (2 to 4 named loads, first = default) on the nine bomb planes; `p.loadout` (plain data, null = the plane's default) used by `armPlane`, `rearmBombs` and `bombsFull` through `loadoutOf`; `validateLoadout(def, list, weapons)` and `setLoadout(p, list, weapons)` in `src/sim/weapons.js` (bomb, weight <= `maxKg`, count up to the default's count, total <= `maxLoad`); `changeSeat` takes `loadout` (plane + load in one request, a bad list falls back to the default; a load alone answers `locked` once the plane is out of the doors or `invalid`); online a guest's `hello` and `seat` messages carry `loadout` and the host validates. Bots keep the default. No UI yet (hangar page, roll-out panel, Esc switch removal and park-in are build steps 2 to 4). Tests in `tests/stations.test.mjs` and `tests/net.test.mjs`.
- **Bomb weight (Planes, 2026-11-06, step 2 of the bomb stations decision):** `weight` (kg) on every bomb, `emptyWeight` and `maxLoad` on the nine bomb planes. Load = bombs carried / `maxLoad` (`loadFraction`, derived from the stations, nothing new in snapshots); `flyingDef(p, world)` in `weapons.js` gives the plane's def with thrust, stall speed, take-off speed and turn rate adjusted (the very same def when empty or without `maxLoad`), used by `plane.js` and the AI. Knobs: `weight` in settings.json and a "Bomb load" tuning section (0.06 / 0.05 / 0.04 / 0.06). `runwayNeeded` re-measured for a full load on all nine (Bf 109 G-6 185, Bf 109 175, Spitfire 135, P-47 300, La-5FN 180, Ki-43 140, Bf 110 300, Mosquito 200, Ju 87 155). Bots open the patrol throttle with the load (else they cruise near the stall and overshoot into flak). Edge-turn tests fly empty. Tests in `tests/stations.test.mjs`. Not yet: fuel weight, weight shown in the HUD.

- **Hangar rollout text (UI, 2026-11-06):** the HUD said "ROLLING OUT" from respawn, while the plane was still hidden behind closed doors. Now `groundMessage` in `src/render/hud.js` follows the exit phase: "HANGAR DOORS OPENING", then "WAITING FOR THE WAY TO CLEAR", then "ROLLING OUT" once the crew push it out. Also the pilot name under the plane: it was drawn at full size and opacity while the plane was still small and faint (pushed out of the hangar); the name is now off while the plane is pushed out and fades in (0.8 s, `nameAlpha` in `src/render/renderer.js`) once the pilot has the controls. Noticed, not changed: the title screen's key-hint line renders in odd mixed case ("SwaCe/L.mOuSe") at small size.
- **Bomb stations (Planes, 2026-11-06, step 1 of the Decisions entry):** `bombOffset` and `armament.bombs` replaced by `hardpoints` + `loadout` in `planes.json`; the sim holds `p.stations` (`{hp, def, loaded}`, built in `armPlane`) with `bombsLeft`/`bombsFull`/`nextStation` in `src/sim/weapons.js`, and airfield rearm, AI (bomb choice, impact prediction), HUD, `recover` and the tuning panel (one section per bomb type) read through them. Release by `group` order: crutch one bomb, rack its pair together, bay a salvo on a press then one by one while held. New `sc_50`. Ju 87: SC 500 on the crutch + 2 SC 50 pairs on wing racks. Mosquito: bay (salvo of 2 GP 250) + wing rack pair (4 bombs, was 2). All others: one `crutch` hardpoint called `centre` at the old offset, same behaviour. Not yet: weight, hangar editor, visible bombs, bay doors. Tests: `tests/stations.test.mjs`.

- **Edge turn without wheels (2026-11-05):** the map-edge turn now plays a new `edge` row of the plane frame sheets (the ground-turn swing drawn with the gear up) instead of the gear-down `turn` row; `transientFrame` falls back to `turn` for a sheet without it. Rebuilt for every plane except the Ju 87 (fixed gear, sheet not rebuilt, still uses `turn`). `tools/make-sprites.mjs`. Checked by comparing the rows in the browser; not flown by eye. Tests pass.
- **Outline Lab: automatic first trace (2026-11-05):** Fit part to drawing / Fit all parts (ghost preview, one undo step, hit count as the template check), automatic station placement (Douglas-Peucker, tolerance half a sprite pixel, `re-place stations`). Snap-to-line for dragged points was built and removed again (owner: not needed, the fit does the job and hand tuning wants control). Added while tracing the Ju 87 D-5 with it: Add part (radiators, gun tray, nacelle, spine, Bump x3, Wheel spat; parts a borrowed model does not read are drawn as plain solids), Make a mirrored pair, main wheel in the plan view, Shift+drag and Duplicate point, stations in order while dragging (points within half a pixel keep their listed order), side-view wing root handles for edge-table wings, defaults snap-to-pixels off and sprite 0%. Pure logic in `tools/edgefit.mjs` with tests on synthetic images; edge map built in the browser from the stored picture, never saved. Details and limits in `notes/outline-lab.md`.
- **Smooth turn at the map edge (2026-11-05):** at the invisible wall the plane turns back in three steps instead of snapping round. 1) It levels out: the nose eases to horizontal along a smooth path, taking longer for a steeper entry (`takeoff.levelRate`, about 1.5 x angle / rate seconds), faster (up to twice) if the path would reach the ground or ceiling, your steering fading out over the first 0.3 s, speed held, rolling locked, an upside-down plane staying upside down. 2) The runway turn-round frames play (`edgeTurn` 0..1, `takeoff.edgeTurnTime` = 1.2 s) while the plane drifts on, its outward speed following cos(PI t) so it stops at the half way mark, shown head-on, where it flips (angle mirrored, pivoting on the main wheels, pilot kept upright), then speeds up the other way. 3) It flies on level at normal speed. Both start as far from the wall as they need (`levelPlan`), so the plane stops at the wall and never leaves the world (a plane that is dying, blacked out or tumbling gets no autopilot and bounces as before). The camera rests during the swing (`cam.rest`). The interpolation doesn't blend the angle across the flip tick (`edgeFlip`). A random line from `hud.edgeMessages` (WRONG WAY, NICE TRY, THE MAP HAS ENDED, DYING LATER INSTEAD, DENIED BY GEOGRAPHY, FLAT EARTH CONFIRMED; never the same twice running) shows when the swing starts. `src/sim/plane.js` `stepAir` and `levelPlan`, `transientFrame` in `src/render/renderer.js`, `tests/edge-turn.test.mjs`. The propeller disc flips with the frames of an upside-down plane (`drawPropDisc`). The frames are the gear-down ground ones, so the wheels show. The owner flew it and called it great (2026-11-05); the disc fix is checked by the maths only, not by eye.
- **Camera zoom no longer snaps at take-off or respawn:** the scroll-wheel zoom factor was set back to 1 in one step at each take-off and respawn, so a zoomed view jumped. Only its target is reset now (`updateZoom` in `src/render/renderer.js`) and the existing spring (`wheelSmooth`) eases the view home. Tests pass; no test for the easing (it lives in the renderer) and not tried in the browser, so please zoom with the wheel, take off and respawn once.
- **Outline Lab, side view (first part):** `outline-lab.html` + `src/ui/outline-lab.js`: load a blueprint from disk (kept in this browser only), calibrate by nose and tail, drag the outline points over a pixel grid (one step = one sprite pixel), live preview at game size and x4, Save to `data/outlines/<plane>.json`, gear into `planes.json` `wheels`, a Build sprites button (the dev server runs `tools/make-sprites.mjs`), and New plane... (a scaled copy of a finished plane as the starting point). The 8 finished planes now build from outline files with byte-identical sprites; the Mosquito FB.VI side view is traced (`data/outlines/mosquito.json`, no model code yet). `tests/outlines.test.mjs`. Tried by the owner on the B-239 and the Mosquito; fin editing, the tail-point fit and the sprite area were fixed along the way. Notes: `notes/outline-lab.md`.
- **Outline Lab, plan view (2026-11-05):** Side view / Plan view switch in the editor, with its own picture and wingtip calibration (nose + both tips, span = the plane's span), draggable half widths for every body part and `le`/`te` [z, d] edge tables for wing and tailplane (formula wings convert to points; `tools/planform.mjs`), a top-view preview rendered by the real model. The finished planes' outlines and sprites are unchanged. Not yet tried on the real Czech Mosquito sheet. Notes: `notes/outline-lab.md`.
- **Outline Lab, blueprint library (2026-11-05):** "Pick from library…" (list) and "Upload to library…" buttons in the lab; the dev server lists, serves and saves image sheets in a folder outside the repo (`tools/blueprints.mjs`, `/api/blueprints`; names sanitised, images only, 40 MB, never overwrites). The folder is the private notes repo's `milestone6/blueprints/`, its path in the git-ignored `.blueprints-path` (or the `BLUEPRINTS` variable); the lab says so when it is not set. Picking loads the sheet into the usual per-plane, per-view IndexedDB picture. Load picture, Pick, Upload and Calibrate now ask before replacing a calibrated picture. `tests/blueprints.test.mjs`. **New plane…** now opens a picker of the planned planes (`PLANNED` in `src/ui/outline-lab.js`, real length and span from memory: check against the sheets; also the Zero, the heavy bombers and a Bf 109 F-4 rebuild) and loads the matching library sheet on the side view. Tanks are not in the picker: the lab has no tank support yet. The plane list shows full names like the picker ("Spitfire Mk IX (UK)"). Notes: `notes/outline-lab.md`.
- **Planes can lift off from plain ground again:** the cause was rolling friction on grass (`GRASS_FRICTION` 1.6×), which for the weaker-engined P-47D, Bf 110 and B-25 capped full-throttle speed on flat grass at 59, 56 and 55, below their take-off speeds (66, 66, 56); the other planes only just made it, and any uphill slope stopped them too. Grass friction in `stepGround` (`src/sim/plane.js`) is now eased off per plane just enough that top speed on flat grass is 15% above take-off speed (`GRASS_TAKEOFF_MARGIN`, a code constant like `GRASS_FRICTION`, no data change). Runway behaviour is unchanged. Headless test for every plane in `tests/grass-takeoff.test.mjs`; not looked at in the browser, so please try a take-off from grass with the P-47 or Bf 110.
- **Freeze after Start engine is gone:** rechecked in the browser pane (`?mute`, Single player, Start engine) with a long-task observer and a frame-gap check: nothing longer than 281 ms in the 5 s after the click (one 157 ms task on opening the menu), and 60 fps afterwards. No code change; the old stall went away with the hangar animations. The only ~1 s frame gaps seen were the browser pane pausing between tool calls.
- **Belly scrape when gear is raised on the runway:** pressing G on the ground (not while the ground crew is servicing the plane) now calls the existing `bellyLand` in `src/sim/plane.js` (`updateGear`): the plane drops onto its belly, engine stops, propeller bent, damage as a belly landing, and the usual `bellyLanding` event gives the crunch sound, sparks and the belly-scrape loop while it slides. No new tunables. Headless test in `tests/field.test.mjs`; not looked at in the browser, so please press G on the runway once and check the sparks, sound and drag feel right.
- **Crash shockwave hits infantry:** every crash (`crash()` in `src/sim/plane.js`) calls `crashShockwave` (`src/sim/ground.js`): soldiers of either side within `crashBlastRadius` (30) of the wreck take `crashBlastForce` (1.5) × their hit points at the wreck, falling off linearly; no score for it. Both values are in `collisions`, the tuning panel and TUNING.md. Headless test in `tests/ground.test.mjs`; not looked at in the browser, so please crash near some infantry and check the radius feels right (the soldiers die with the usual blast gore).
- **Gunsight hidden until take-off:** the sight no longer shows while the plane rolls out of the hangar (where it sat on the wrong side, the plane still facing away) or while it waits in the queue. On the ground it appears only once the throttle is opened (and the hangar exit is over), fading in over 0.3 s; in the air it always shows. So it also hides on the ground with the throttle closed after landing. Render only (`drawSight` in `src/render/renderer.js`). Checked in the browser for the roll-out and idle states; the fade-in on throttle open was not seen (key hold could not be driven), so please try one take-off.
- **Plane switch mid-flight comes out of the hangar:** the sim already sent the new plane to the hangar (`changeSeat`), but the menu switch happens between ticks and `main.js` still held the pre-switch pose maps (`before`/`after`); `writePoses(world, after)` then put the old in-air position back over the new plane every frame, so it showed up mid-air and dropped upside down where the old one was. `resetPoses()` in `src/main.js` refreshes them after a switch (single player and a guest's request to the host). Old plane keeps its behaviour: it burns and falls as a wreck. Headless test in `tests/bailout.test.mjs` (hangarStart world); the draw fix itself is not checked in the browser (a real in-air Esc switch could not be driven reliably), so please try it.
- **Blood stays inside the plane:** the blood a plane gets from running soldiers down is drawn on an offscreen layer and masked to the sprite frame's opaque pixels (`drawPlane` in `src/render/gore.js`, `destination-in`), so no splat shows outside the body at any angle or facing. Tests pass; looked at only for load errors in the browser, not zoomed on a bloodied plane. The mid-roll and ground-turn frames draw no plane blood at all (as before).
- **Fire waits for the ground crew:** on your own airstrip a fire is only put out once both crew stand at the plane (`crewAtPlane` in `src/sim/fire.js`); `crewTime` counts from their arrival, not from the plane stopping. The time keeps running while they walk out, so a far-off landing can still burn out. With the throttle held open no crew come, so the pilot puts it out alone (`pilotTime`). HUD shows GROUND CREW COMING until they arrive. Checked by headless tests (`tests/fire.test.mjs`; the bot fire test gets +15 s of fire so the landing and walk fit), not in the browser or online. Shares a cause with the "Ground crew pass" backlog item only in that the fire bar did not follow crew state; the bar/sound/task-order problems there are separate.
- **Out of the hangar:** at the start of a game and after every respawn a plane stands inside its hangar, engine idling, facing the camera. The doors open, two crew push it out (drawn from 90% size up to full: the illusion of coming closer), it turns into the runway using the sheet's `exit` row (head-on to side view; the Shift turn row passes through tail-on, which had every plane leave the hangar backwards until 2026-11-05; the plane starts with its main wheels at the door centre so the turn does not hop), and the crew push it to its place in the line; then the crew walk home and the doors shut. A human pilot can take over by opening the throttle once the turn is done. Planes leave one at a time (oldest first); an idle plane in the first place is shoved up the line, the line holds `queueSize` planes, and the first place is right at the door (`exitClear` 0). Sim: `exitTo`/`exitPhase`/`exitT`/`exitSeq` on the plane, `door`/`doorHold` on the hangar, `stepHangarExit` in `src/sim/plane.js`, `stepHangarDoors` in `src/sim/ground.js`, push crew in `src/sim/airfield.js`; snapshots need nothing extra. New `hangar-shut` and `hangar-d1`..`hangar-d14` sprites (15 door steps; the hangar was widened to 44 x 18 units with a 22-unit doorway on 2026-11-05 so a Mosquito or Bf 110 fits, and the exiting plane shows faded, `exitStartAlpha`); Hangar tunables in the tuning panel and TUNING.md. Checked headless and in the browser, not online and not by ear. Shoved planes ahead are moved without crew (only two crew per team). The airframe creak ignores the turn out of the hangar. The "ace outflies easy" bot test margin went from 1.5 to 1.3 over 16 seeds, as the roll-out shifts bot timing.
- **Fire sound stays with the abandoned wreck:** `updateFires` (`src/audio/soundscape.js`) stopped a plane's fire loop and then updated the stopped loop in the same pass. The player's plane keeps its `id`, which is the listener (centred, full level), so the dying fire was re-raised on the player's own plane. It now stops cleanly; the wreck (new `id`) has its own spatialised, distance-faded voice. Not checked by ear and no headless test (needs browser audio). The belly-scrape loop in `updateBellies` had the same stop-then-update bug and got the same fix. The real leak behind the carry-over: a crashed wreck leaves `world.planes`, so its fire loop was never stopped; `stopGone` now stops loops of planes no longer in the world.
- **Plane sounds follow the plane on a side/plane switch:** a switch keeps the plane's `id` but swaps its `def`, and the engine voice and airframe layer host were cached by id only. `engineFor` and `updatePlaneLayers` in `src/audio/soundscape.js` now rebuild when `def` differs (same path on guests, whose patched `def` changes in place). Checked by test (`tests/bailout.test.mjs`) and by reading the code, not by ear.
- **Sound Lab keeps tab and scroll on reload:** the active tab, selected sound, vehicle/design pick and both scroll positions are kept in `localStorage` (`soundLabView`, `keepView` in `src/ui/sound-lab.js`); blocked storage just starts fresh.
- **Rattle stops when it should:** a wreck makes no airframe layer sounds at all, and the rattle layer is silent with the engine off or the plane standing on the ground (`updatePlaneLayers` in `src/audio/soundscape.js`, `quiet` in `createLayerHost`). Checked by tests only, not by ear.
- **Ground fire flames always rise:** every flame leaves with its own upward kick, so a burning plane that stands still no longer burns low (`emitEffects` in `src/render/renderer.js`). Visual only; the sim and snapshots are untouched. Not the same cause as "Fire effect carries over to the next plane".
- **Gunsight preview in the options menu:** the HUD page shows a strip with the gunsight above its settings, redrawn live as style, colour, opacity and distance change (`src/render/sight.js`, shared with the HUD).
- **M key works in the menus:** mute toggles on the title, options and setup screens too (`src/main.js`).
- **1. Flight:** throttle, A/D absolute rotation with fine-aim taps, roll, stalls, slow-speed turn bonus,
  ceiling blackout, take-off and landing, look-ahead camera with speed zoom and vertical lead.
- **2. Combat:** guns per weapon class (about 60% of historical rate), tracers, bombs, craters, damage,
  fire, shoot-downs.
- **3. Airfield:** fuel and engine-out glide, ground crew repair → refuel (restarts a dry engine) →
  rearm, stranded recovery.
- **4. Ground war and LDtk maps:** maps are LDtk projects (`maps/*.ldtk`) with an importer. Flak (fly
  low), MG nests (fly high), infantry, tents, towers, buildings: all destructible for points, and they
  shoot at planes in the air and on the ground. Radar stations feed your scope (damage degrades it,
  destroyed it goes dark). Fire is an emergency landing (about 20 s to live; pilot 5 s in a field,
  ground crew 1.5 s at home). Tank waves from each side's depot with infantry, a hangar they shell,
  a river with a bridge that engineers rebuild. Synthesized sound for all of it.
- **5. Proper bots:** wingmen and enemies, set per side (count and level) in the tuning panel. Easy /
  normal / ace levels from data: reaction time (and how stale their picture of a target gets), lookout,
  aim, firing discipline, turn fighting (throttling back for the tightest turn), stall margin, evasion,
  flak respect, bombing accuracy, when to go home. They take off in turn, patrol between the front and
  home short of enemy flak, chase what they see or their radar shows (a destroyed radar blinds them
  beyond their lookout), break when someone is on their tail, cover a teammate's attack instead of
  queueing behind it, and steer clear of collisions, the ground and trees. They bomb enemy tanks
  closing on their base (the release worked out from the bomb's fall; never their own runway or the
  bridge) and strafe troops near home or their own engineers. Low on fuel, ammunition or hit points they
  fly a proper circuit home, land, wait for the crew and take off again; burning or with a dead engine
  they land at home if they can make it, otherwise in the nearest clear field towards home.
- **Extras:**
  - ~~Bf 109 F-4 for the player~~ (plane removed 2026-11-07).
  - Retractable gear with G override, belly landings, taildragger ground attitude, long take-off roll.
  - Graded collisions (fatal / hard / graze) with uneven damage shares, the taran prop-into-tail
    strike and wing pull.
  - WWII radar CRT: sweep, afterglow, IFF pulse, low-level gap.
  - Looking around with the arrow keys or the mouse (sticky; per-plane rear visibility). Mouse look and
    the wing wobble were switched off by default in `68c767d` (settings only; code and options remain).
    Left mouse guns, right mouse bombs.
  - Persistent damage report and LAST FLIGHT report with cause of death.
  - Runway damage: the runway is open, damaged (short, risky take-off) or closed by its longest
    crater-free stretch against each plane's take-off run. Smaller craters on concrete (bombs and tank
    shells), so closing one takes a raid of 2-3 good hits. Closed: you wait off the runway while the
    crew fill a crater about every 20 s (slower with a damaged hangar, none with it destroyed:
    grounded). Points for cratering the enemy runway, a bonus for closing it. RWY lamp on the HUD.
  - Forgiving landings: a little too fast or steep is a hard landing that bounces and damages the
    plane (nose-down bends the prop, a bad one folds the gear); a stall in the last metre is a heavy
    plop. Crashes say which limit was broken and by how much; LDG SPD / ANG cues on approach.
  - Field landings: stranded away from home, wait for recovery (the plane comes home damaged, not
    lost) or press B to abandon it (a fresh plane, counted as lost). Taxiing into a building is a
    bump; diving into a tank destroys it with the plane; flying low through enemy infantry cuts them
    down.
  - Map 30% longer (4680) with landscape zones painted in LDtk: long, nearly flat fields to land on,
    level villages with their houses grouped, woods, ridges; neighbouring zones crossfade. Decor
    placed from the zones: hedges and stone walls at field ends, woods, lone trees, barns. Hedges cost
    speed, walls tear the gear off, trees and barns are solid.
  - Gore (off / low / full): blood sprays scaled to the weapon, stains and spreading pools, bodies that
    stay 90 s, torn-off limbs and red mist from bombs, shells, cannon and propellers, bodies tossed by
    blasts, helmets spun high by a prop strike, blood on the nose, windscreen, propeller and your screen
    after running men down. Built on a gore profile so animals can reuse it.
  - Planes as 3D models rendered to pixel art. Animated half roll in the air (always the same way
    round: top, then belly), turning round on the ground by pivoting on the main wheels (nose away from
    the camera, tail-on, round), and the ground loop: Shift while taxiing spins the plane round until a
    wingtip digs in and it's wrecked.
  - Live tuning panel with Save to files; synthesized sound for engines, guns, crew, body, gear,
    collisions.
  - **Online play, first version** (milestone 7): title menu with Single player, Host and Join. The
    host gets a 4-letter room code and picks whether the friend flies with or against them; the friend
    joins any time, in their own plane, taking a bot's place (the bot comes back when they leave).
    Peer-to-peer over WebRTC (PeerJS; its public broker only introduces the browsers). The host runs
    the world; the guest sends a command per tick and gets ~20 snapshots a second, only what changed,
    shown 0.1 s in the past so everything glides smoothly between them; events (shots, hits, crashes)
    are replayed tick by tick for sound and effects. Generic snapshots (`src/net/snapshot.js`): new sim
    state goes online by itself, and `tests/net.test.mjs` checks a busy world arrives whole. A host's
    hidden tab keeps the world running. Free look and tuning are host only.
  - Setup screen for single player and online: a table of the two sides, with planes per side (1 or 2,
    humans and bots together), bot skill and plane per side set by the host, and each player's side and
    plane. Up to 4 players, 2 a side; players replace bots, and bots move when a player switches. Also
    from the Esc menu mid-game, with a 5 s wait between changes.
  - Bailing out (B, anywhere, no second chance) and deserting (changing side in flight): the plane burns
    on empty and the pilot goes over the side, under a parachute (a deserter holds a white flag), to
    march as a soldier for his side. He can be shot, in mid-air with extra gore, and his canopy torn. The
    view stays with him; after 3 s fire gets a new plane.
  - Pilot names on the title screen and in Options, drawn like paint along other players' planes (upside
    down when they are), khaki for your side and dull red for the enemy; bots have none. Switch in Options.
    A name set or changed after joining (Options, mid-game) goes to the host (`name` message, `src/net/names.js`), shows on the plane for everyone and in a "X IS NOW Y" line on the host.
  - Smooth drawing on fast screens (120/144 Hz): every frame draws things part-way between the last
    two sim ticks (a guest: between the last two snapshots), so terrain and ground no longer stutter
    against the plane. One layer for both (`src/render/interpolate.js`); only what's drawn is blended,
    the sim stays exact (`tests/interpolate.test.mjs`).
  - **Options menu** (`src/ui/options.js`), from the title screen and Esc in game: two keys or mouse
    buttons per action (a taken key swaps). Slimmed to three tabs: General (master and music
    volume, mute in the background, fullscreen, dogfight camera, historical markings (on by default
    for now), gore), opened first; Keys; HUD (gunsight on/off, style, colour, opacity, distance; pilot names). Camera, shake,
    mouse look, other volumes, text size and radar outline are design decisions, not options; the HUD
    is metric only. Kept in the browser, written over the data files' values. The game is muted while
    the in-game menu is open. Esc pauses single player (P is gone); online it
    opens the menu while the V autopilot flies the plane. Losing the mouse (the browser's own Esc,
    leaving fullscreen, alt-tab) opens it too. The game's fullscreen (F11 or the option) claims Esc
    with the Keyboard Lock API in Chrome and Edge, so a tap opens the menu and only a held Esc leaves
    fullscreen. Firefox has no keyboard lock: Esc leaves fullscreen, and Resume (or a click on the
    game) goes back into it.
  - **HUD pass:** smaller, smooth text drawn at the screen's full resolution instead of the blocky
    3×5 pixel font, muted read-outs, unit labels, and on-screen hints that name the keys as bound.
- **Audio files reorganised** (`ca8e25f`, `c018df8`, `644af27`): `assets/audio/` sorted into folders by
  use, duplicates removed, every file renamed `<group>-<detail>-<NN>`. Sound Lab uploads are named after
  their slot, filed in the right folder and reuse an identical existing file; the original name is kept
  in the file's source field; `tests/sound.test.mjs` checks naming, duplicates and paths.
- **Performance pass** (`009e1bf`..`5fb410f`; owner confirmed ground stutter gone and the Pages site fine, 2026-11-04; terrain cache untested online, address if multiplayer issues show; findings in `notes/perf-findings.md`): F3 overlay (fps, frame
  gap, CPU ms per part, counters; `src/ui/perfstats.js`) and test switches `?skip=...` / `?cap=1080`. The
  low FPS was an NVIDIA driver limit of 60 fps on the owner's PC (cleared) plus terrain drawing (about
  1000 columns of rectangles a frame, worst when flying low): the ground is now drawn once into cached
  chunks and blitted. Owner measured 120 fps, 8.3 ms gap in a low-flying fight. The canvas-size cap was
  tested and dropped.
- **Performance pass 2: clouds, rain, night** (`ff54f2b`, 2026-11-17, branch `claude/perf-90c597`; numbers in `notes/perf-findings.md`):
  hill ridges and the cloud layer painted once and copied (sky ~1900 -> 5 draw calls, cloud ~950 -> 4), off-screen
  planes and particles skipped, tyres prebuilt; frame CPU ~1.5-2.5 ms -> ~0.6 ms, same look. Sim unchanged (~0.3 ms a
  tick). `tools/perf-bench.js` (console) and `tools/sim-bench.mjs` (sim speed, outcome digest). A hidden browser pane
  is throttled to 15 fps: judge fps with F3 on a visible screen. Owner to check F3 with `?rain&night` in a fight.
- **Shooting through the propeller revisited** (`src/sim/weapons.js`): checked against what's known of WWII
  armament. Which guns are synced matches the real types (cowl MGs and cannon on the 109, La-5, Ki-43,
  B-239 nose; wing guns on the Spitfire and P-47; Bf 110 nose guns clear of the props; the 109's hub
  cannon unsynced). Early mechanical gears did slow with engine speed, but WWII gears fired several impulses
  a turn and constant-speed propellers kept the ratio steady, so synchronising cost only a little rate.
  The slowdown at idle was too harsh (a third of the rate): now full from 60% of max RPM, 70% at idle.
  Still no fire with the propeller stopped (the gear runs off the engine). Not found in sources: exact
  rates per gun, or whether a Luftwaffe electric gear fired with the engine dead.

- **Smoother take-off** (design: owner chose gradual rotation + blended climb-out): holding nose-up at take-off speed rotates the nose on the wheels at `rotateRate` and lifts off at `liftoffPitch`, carrying on from the drawn angle and height (no jump); the turn rate eases from the rotation rate to full over `blendTime` after lift-off. New `takeoff` settings block + tuning panel section + TUNING.md; tests in `tests/takeoff.test.mjs`. The ace-vs-easy bot test now uses 8 seeds (3 were too few to stay stable when take-off timing moved). Not checked by eye in the browser yet; `runwayNeeded` not re-measured (roll is about 20 units longer).
- **Scroll-wheel camera zoom** (`35800f9`..`7c02777`; design in Decisions): `src/render/player-zoom.js`, bindable WheelUp/WheelDown (Camera zoom in / out in the Keys tab), spring smoothing, reset at take-off and respawn, zoom-out relative to the camera's own zoom (`wheelOutMax`) so the speed zoom still shows, limited tightening in fights (`wheelFightTighten`); tests in `tests/player-zoom.test.mjs`. Checked on the ground in the browser pane; the owner has played it and is happy with the feel; the in-fight tightening amount may still be tuned.
- **Sound Lab list shows internal ids:** the Sounds list has two aligned columns, name and a muted id (`gun:`, `sfx:`, `loop:`, `build:`, `layer:`), so sounds can be matched to `soundscape.js` and `data/sound.json`. Long names truncate with the full name on hover. Sound Design tab unchanged (no sound ids there).
- **Friendly collision no longer logged as enemy:** the "shot down" line is now built by `shotDownMessage` in `src/ui/shotdown-text.js`; downing a plane on your own team (e.g. ramming a friend) reads "YOU DOWNED A FRIEND: <callsign>" instead of "ENEMY SHOT DOWN!". Tests in `tests/shotdown-text.test.mjs`. Page loads clean in the browser pane; the in-game collision itself was not staged by eye.
- **Bot names (2026-11-06):** bots take a callsign from `bots.names` in `data/settings.json` (the owner's old teammates' nicknames, spelled as they spelled them), a free one first, picked by a hash of the plane id so `world.rng` is untouched. New HUD option "Bot names" (`hud.showBotNames`, needs "Pilot names on planes"); in TUNING.md. Names go online with the plane. Not seen drawn on a bot by eye yet; the sides screen still says "BOT".
- **Ju 87 D-5 Stuka (2026-11-05):** own model `ju87()` in `tools/plane-models.mjs` from `data/outlines/ju87.json` (side and plan traced by the owner; inverted gull wing with dive-brake slats, long canopy with the rear gunner and MG 81Z, chin radiator, spatted gear, 1943 Luftwaffe splinter scheme, Balkenkreuze, optional fin swastika), sprites built, in `data/planes.json` (Germany, dive bomber; two wing MG 151/20, rear gunner MG 81Z as an AI turret, one SC 500 bomb). New: `fixedGear` (the gear never retracts: sim `updateGear`, renderer `drawGear`; G does nothing, drag stays with the gear down) and the `sc_500` bomb. Level top speed about 103 (410 km/h real), take-off roll about 114. Values estimated from the real type, to review in flight. The 4 x 50 kg wing bombs are not in yet: a plane has one bomb slot until the loadout editor (see the external bomb mounts item). Tests: `tests/ju87.test.mjs`. Notes: `notes/milestone6.md`.


## Milestones ahead

6. **Six nations × 3 planes, and their tanks:** data-driven stats and sprites, following the Bf 109
   pattern, all 1943 types. Roster (decided):
   - **Germany** (fast climb): Bf 109 G-6, Bf 110 G-2,
     Ju 87 D-5 (was D-3); tank Panzer IV Ausf. H.
   - **UK** (tight turn): Spitfire Mk IX (replaces the placeholder `fighter_v12`), Mosquito FB.VI,
     Hurricane Mk IID "tin opener" (40 mm, in the dive-bomber slot: the RAF had no real dive bomber);
     tank Churchill Mk IV.
   - **USA** (heavy armament): P-47D Thunderbolt, P-38J Lightning, A-36A Apache; tank M4A1 Sherman.
   - **USSR** (rugged): La-5FN, Pe-3, Il-2M3 Shturmovik (attack slot); tank T-34/76 model 1943.
   - **Japan** (light, agile): Ki-43-II Hayabusa, Ki-45 KAI Toryu, D3A2 "Val"; tank Shinhoto Chi-Ha
     (thin armour).
   - **Finland** (tough): Brewster B-239, Blenheim Mk IV with gun pack (no real heavy fighter),
     Ju 88 A-4 (Finland's dive bomber from 1943); tank BT-42.

   Two-seaters get a simple AI rear gun now (mouse-aimed seats come with milestone 12). Twins get two
   prop discs and one engine sound until the sound pass. Plane choice from the tuning panel until the
   hangar. Build order: Spitfire IX, the other fighters, heavy fighters, dive bombers, tanks.
   **Heavy fighters done 2026-11-07** (P-38J, Pe-3, Ki-45 KAI, Blenheim Mk IV; own models, planes.json entries, owner-approved outlines, values estimated and still to check in flight). Next: the dive bombers (A-36A Apache, Il-2M3, D3A2 Val, Hurricane IID, Ju 88 A-4), then the tanks; see [notes/milestone6.md](notes/milestone6.md).
   Later, rare heavy tanks (Tiger, KV-1S) worth more points.
7. **Online multiplayer** (decided): online, each player in their own browser. **Host-authoritative**:
   the host's browser runs the real sim; guests send their per-tick commands and receive world
   snapshots (~20 a second), interpolated on their screen (prediction for your own plane can come
   later). **Peer-to-peer over WebRTC (PeerJS)**, so it works from GitHub Pages with no server of our
   own: share a room code to join (a relay/TURN fallback for strict networks later). First version: 2
   players, on opposite sides or the same team, bots fill the other slots (e.g. 1p + 1b vs 1p + 1b);
   then up to 4, and gunner seats when the crewed bombers come. Build everything after this net-aware.
   **First version done** (see Done). Still to come: prediction for the guest's own plane (it reacts
   one round trip late), a TURN relay for strict networks, more than 2 planes per side as an option
   (the rules allow it: MAX_PER_SIDE in src/sim/seats.js), 3 and 4 players tried over real connections,
   the host seeing guests' ping. Mid-game plane changes move to the hangar when that's built; B stays as
   the way out of a plane in flight.
8. **The front** (decided, see Decisions, "Direction: the front"): the player as air support for an AI
   ground war along a chain of five targets with real effects, battle directors launching events
   (paratrooper drops first), the final battle at the enemy airfield, mirrored and online. First map: the
   **Kursk salient**, redesigned. Step 1, the pace of the ground forces (faster tanks, infantry in trucks), is **done**
   (see Done); step 2, light and heavy flak on today's map, is **built** (2026-11-16, see Done); next is step 3, AI bomber
   raids high (heights first, decided 2026-11-16); the target chain on the redesigned map is step 4.
   Takes in the old backlog items "Objective map features", "Bots raid the enemy base", "Trucks and infantry
   logic" and "Infantry travel to the front in trucks".
9. **Hangar:** plane choice in the hangar screen, parking in with H and the roll-out are **done** (see Done).
   The loadout editor is built but switched off (`LOADOUT_EDITING` in `src/ui/hangar-logic.js`). Still to do:
   the paint editor (base colour, camo, nose, markings, squadron number, saved locally) and the roll-back
   animation when the plane is changed after the doors have opened.
10. **Match setup and music:** menu, rules (winning and losing as the front defines them: taking the enemy
    airfield), dynamic layered 1940s score (calm patrol layer, combat layers fade in), radio callouts per
    nation in its own language.
11. **Progression:** unlocks between matches as **sidegrades** (more options, not more power), saved profile.
    How they are earned is open (the owner is unsure about a currency).
12. **Crewed bombers:** a gunner's seat has a **crosshair aimed with the mouse** within the turret's
    arc (left click fires; the mouse only aims turrets while you're in a gunner seat). The pilot gets a
    **bomb indicator** (where the bombs will land). Solo: you fly and bomb while AI gunners man the
    turrets; with friends, each takes a seat, and bots fill the empty ones.
13. **Heavy bombers:** four-engined 1943 heavies per nation where they existed : B-17F, Lancaster B.I/III,
    He 177 A-3, Pe-8 (rare), G4M1 as the closest Japanese type (a twin); Finland has none), historically accurate 3D models
    like every plane. Big, slow, tough, many gunner seats, a bomb aimer, huge loads; crews of players
    and bots as in milestone 12. **First use: the AI raids in the front's final battle** (milestone 8), which
    players escort or intercept (merges the old backlog item "Bomber escort mission"). Later **selectable as
    a regular plane depending on the scenario** (e.g. a raid map), not in every match.
14. **Lighting and the night raid theme:** a general lighting layer, by day too: explosions and
    muzzle flashes light up the ground, planes and buildings around them; fires, burning wrecks and
    tracers glow; buildings, hangars and the airfield emit light (lit windows, runway lamps); lights
    cast onto smoke. Then the night raid: sweeping searchlights that catch and cone you (flak gets
    accurate), exhaust glow (throttle down to hide), tracers give you away, shootable searchlights,
    pathfinder flares, night-fighter radar (Lichtenstein) and Schräge Musik.
15. **Sound pass:** Tool: the Sound Lab (`sound-lab.html`). Stage 1 done (sound list with done ticks and notes, engines, tanks, guns, mix, vehicle list, shared builds, twin engines detuned). Stage 2 done (recordings on guns, one-shots and loops, engine and tank clips, own layers in a shared library driven by game values). Stage 3 done (live link to a running game, engine under auditions). Sound Design tab done (engine picker, slots with hover help, Test Flight, recorded start-ups, synth toggle). Rpm finder done (Find rpm on engine clips, suggest only, see Decisions; measuring on upload still to be tried with a new clip). Per-file `weight` (how often it is picked at random) and `gain` (its own volume) in groups done. Next stage: sliders for synthesized one-shots and loops. The synthesized sounds so far are placeholders. Rework them properly: reshape the
    generated sounds, mix them with recordings (CC0 samples, licences checked, downloads approved
    first), and add effects (per-environment reverb, filtering, distortion, compression). Also ambience
    per map, the Jericho siren and night-raid sirens. Hold off on fine-tuning sounds until then.
16. **Polish:** balance.

Then: more themes, co-op missions, matchmaking.

## In progress

- **Design — Kursk map and the target chain (discussion):** the blockout is built (Done, "Kursk map, first pass"); the
  owner flies it (`http://localhost:8080/?mute&map=kursk`), then topics 2-6 are discussed in a fresh session (Decisions,
  "Direction: the front", "Kursk map, first pass").

- **Owner test flight of milestone 8 step 3 and the weather (Gameplay):** raids, heavy flak against them, the cloud layer,
  rain (`?rain`) and searchlights (`?night`) are built and pushed but not yet flown by the owner; the step 3 Done entry
  waits for that flight (handover: `notes/milestone8-step3.md`).
- **Merge dramatic crashes (Gameplay):** built in its own session on branch `claude/dramatic-crashes-bfc292`; merge into
  `main` when the owner says it is finished (perf and anti-tank guns were merged 2026-11-17).
- **Planes — truck follow-ups:** all six truck outlines are traced and built (2026-11-08: Opel Blitz, Bedford QLD, GMC CCKW, ZIS-5, Isuzu Type 94, Ford V3000S; see Done). Left: wheel-spin frames for the trucks, a Lab handle for the trucks' national markings (the GMC's star is edited in the file), a driver in the cab; the game lighting the trucks' headlights on night maps (the sprite json has `lights`: part of the lighting layer, item 14).

## Backlog
- **Long runs and night runs on Linux (Tools):** the "visible window" rule in `CLAUDE.md` and `tools/night-start.ps1` use Windows-only `Invoke-CimMethod`/`cmd.exe`; there is no PowerShell on Linux any more (decided 2026-12-03). Pick a Linux way to start a run in its own terminal window the owner can watch and close (e.g. a new terminal tab), port `night-start.ps1`, and update the rule.
- **Bots creep into heavy flak on patrol (Gameplay):** turning round over the top at the end of the patrol beat, a bot climbs a little each time; at 900-1000 up it is inside heavy flak reach, which the beat ignores (`flakLine` in `src/sim/ai.js` judges at cruise height, 220, where heavy guns can't reach; the cloud perch has the same gap). Measured 2026-11-18 in the bots test over 8 seeds: a normal Bf 109 up to 18-19 s in reach in 180 s, old and new ground alike; the test allows 2 s for now.
- **Hangar work noises (Sound):** while your plane is inside the hangar (behind the doors, the hangar panel open), play the crew at work: tools, metal, voices, a muffled engine run-up; ambience under the panel, gone once the doors open.
- **Fly the Stuka fix (Gameplay):** part 3e made dive bombers reach `bots.bomberRange` and bomb tanks under flak (headless: 0.8 → 8.8 bombs a run, no patrol sawtooth); the owner hasn't flown it yet. Check: `?plane=spitfire&enemy=ju87`, do the Stukas go for tanks and bomb?
- **Bots too easy against the player (Gameplay):** after part 3e (bots now fight the player instead of running) the owner found them maybe too easy to play against (2026-11-12). Player-only knobs keep the balance tools clean: `bots.playerPull`, or a level's aim/evade numbers against humans. After part 4.
- **Bomb balance follow-ups (Planes):** play-test `bombFactor` 0.6 against the ground-combat stall (more if needed: longer rearm with heavy loads, stronger tank AA); Spitfire/P-47 wing-rack offsets are guesses; optional loads checked against sources (Ki-43 racks to 250 kg, Pe-3 nacelle bay + external racks with a 700 kg overload, Blenheim metric bombs) only if they help play; a 454 kg bomb for the P-47/P-38; Bf 109 4×50 rack and Bf 110 second crutch need a hardpoint capacity that isn't taken from the default load.
- **Truck engine sound (Sound):** trucks play the tank engine for now (`updateTanks` in `src/audio/soundscape.js`); give
  them a sound of their own in the Sound Lab (Opel Blitz and ZIS-5 first). The tank layers' `speed` driver tops out at 10,
  below the new tank speed 12: check the tank sounds' speed range in the Lab.
- **Vehicle headlights at night (Gameplay):** when the night maps and the lighting layer (item 14) are done, light the trucks' headlamps (and tank lamps) from the `lights` list in each truck's sprite json (pixel centre and radius, beam pointing forward).
- **Tank detail list (Planes):** hand-placed extras on a tank outline (tools on the mudguards, exhaust, hatches, spare track links, headlamp), rectangles and circles at d and h, edited in the Lab like the markings.
- **Infantry at real scale (Planes):** the squad drawing (`drawSquad`, 13 scenery pixels, 2.6 m) is 1.5 times too big for the planes' scale; redraw them as 0.1 m pixel sprites (17 px) from the Lab, then drop the tank's `spriteScale`.
- **Review the propeller sound system** (Sound): the engine synth makes a propeller whomp (`prop`) and prop wash noise
  (`washBase`, `washLoad`) in `src/audio/engine-worklet.js`, set per shared build in the Sound Lab (`builds.<name>.synth`).
  Owner to review it; after the engine cut a dead engine keeps only the wash, which sounded synth-like. Maybe quiet or
  silence the wash on a dead engine, and check it beside the recorded clips (owner, 2026-11-08).
- **Remove the FPS counter at 1.0** (UI): the HUD shows `FPS` above `SPD` (`fpsNow` in `src/render/hud.js`), added 2026-11-08 as a debug read-out. When we do 1.0, discuss whether it stays (owner, 2026-11-08).
- **Nametag polish** (UI): minor roughness left in how the name moves during runway turns (owner, 2026-11-07, not now); map-edge turns and rolls unchecked.
- **Plane roles: step 4** (Gameplay): settled 2026-11-11, see the Decisions entry "Plane roles and balancing plan", step 4. Five sessions in order: 0 set-piece duel tool, 1 flight mechanics (done 2026-11-11, see Done), 2 guns and damage (done), 3 bot-role pass and retrain (3a role tactics, 3b duel failures and trainer traps, 3c thin-air turns and the boom pass done 2026-11-11; night runs after 3c launched by Windows, read them first: `notes/bot-roles.md` "Part 3c"; 3d skill levels and the rest of bot life done 2026-11-12, `notes/bot-roles.md` "Part 3d"; night runs after 3d read and committed; 3e the owner's test flights done 2026-11-12, `notes/bot-roles.md` "Part 3e"; part 4 the auto-tuner built 2026-11-12, see Done and `notes/auto-tuner.md`; the design pass, the Zero and the air-to-air tuner built 2026-11-12 (Done); **next: the 8 h run, then the owner's test flights and Apply**), 4 the auto-tuner (16 h hands-off run). Slasher and gunner-defence "run" tactics, weight cost, bomb drag and jettison still open (steps 3 and 5).
- **Review the bot plane mix** (Gameplay): bots now pick fighters 75%, heavy fighters 20% and the Stuka 5% (`bots.mixFighter/mixHeavy/mixDiveBomber`) and change plane after 2 to 4 deaths (`switchMin/switchMax`); play a few matches and review these numbers. The Mosquito is not in the mix yet.
- **Bullet drop: yes or no?** (Design): decide whether bullets should fall under gravity; a discussion first, the outcome goes in Decisions.


- **Infantry wave mission** (Gameplay): waves of enemy infantry advance on the player's base and the player has to mow them down with guns and bombs to stop the assault.
- **Stuka dive siren** (Sound): the Ju 87 D-5's Jericho siren (Jericho-Trompete) howling while it dives; a sound that rises with dive speed, needs a recording or a synthesised layer in the Sound Lab.
- **Ground crew positions when pulling the plane from the hangar** (Gameplay): the crew look a bit off while they drag the plane out (owner, 2026-11-05); needs a look to say where they stand wrong (related: the ground crew pass below).
- **Outline Lab: trace refinements** (Planes): ideas left from the automatic trace: fit the plan-view half widths of the fuselage under the wing and radiators (manual now), keep a fitted fuselage's top-line kink under the fin out of the station list, tune the search window and edge strength per plane after the next few traces, a "nearest/outermost" switch if cluttered sheets need it.
- **Outline Lab: more gunner dot options** (Planes): the dots (see Decisions, "gunner dots") draw crew sphere, barrel and mount `open`/`box`/`dome`. Left for later, as planes need them: mount `ball` (belly/tail turret, first bomber) and a tail-turret housing, nose/chin glazed bubble, open ring mount with shield, streamlined fairing; twin/quad barrels (count and spacing), barrel styles (jacket, flash hider, size from the weapon); crew look (seated/prone) or hidden crew; rest direction apart from the arc's middle; mirrored pair for waist guns; a turret dropdown per dot (which `turrets` entry it controls, several dots per entry) and an editable weapon for existing turrets. Ask the owner which first.
- **Outline Lab: underside point features** (Planes): bomb racks, gun ports and similar small things that sit at a position (d, z, side) are not outlines. Settle the data first (which types; `hardpoints: [{type, d, z, side}]` in the outline file; draggable markers in the lab over the underside picture; model code to draw them; whether they show in the side sprite), then build. Ask the owner first.
- **Outline Lab part 2** (Planes): the plan view is built (see Decisions); the Mosquito's side and plan view are traced (2026-11-05); the automatic first trace is built (see Done); nothing further planned (the pixel touch-up layer was dropped); see `notes/outline-lab.md` and the Outline Lab decision. The Mosquito has its own model code and is in planes.json.
- **External bomb mounts and visible bombs** (Planes): planes get external racks, and undropped bombs and tanks show on them until released (needs the hangar loadout editor, model code and renderer); the Mosquito FB.VI carries bombs and tanks under the wing.
- **Add the Zero (A6M)** (Planes): the Japanese navy fighter, which is not in the milestone 6 Japan line-up
  (Ki-43-II, Ki-45 KAI, D3A2). Blocked until the Outline Lab is finished; ask the owner for the 3-view and the
  variant (A6M5 fits 1943) first.
- **Surface-dependent landing sounds** (Sound): a soft thump on grass and dirt, a clatter on pierced steel planking, and a braking skid on concrete (a loop, like the belly scrape); the tyre chirp covers runway touchdowns only.
- **Review the synced-gun rate change** (`f57a322`, built by mistake in a session that should only have added this line):
  cowl guns now fire at 70% of their rate at idle (was about a third), full from 60% of max RPM. Owner to
  review the evidence (see its Done entry), the numbers and how it plays before it stays. Original ask:
  revisit the shooting-through-the-propeller rule, check whether planes really did this, adjust accordingly.
- **Theatre markings (decide the theatre per nation first):** Germany: Eastern Front yellow (fuselage
  band, wingtip undersides, lower cowl) or Mediterranean white band; P-47: European white cowl ring and
  white fin and tailplane bands (its cowl ring is yellow for now). Markings that aren't the same both
  ways round (the Finnish hakaristi, the German fin swastika) show mirrored when a plane flies left.
- **Redo all ground building assets, fitting the time and place** (Planes; owner, 2026-11-08: at a later
  point): 1943 architecture for the front a map is fought on (Kursk first: izbas, a collective farm, a
  railway station, Pak and ZiS-3 positions, trenches; later Karelian log houses and saunas, Sicilian stone
  villages, Tunisian farms, Pacific huts), and military buildings (hangars, depots, radar, bunkers) styled
  after the nation that owns them.
- **Dramatic crashes:** only a head-on hit kills at once. A glancing hit (a wing clipping a tree, a
  building, a hill, another plane) starts a short, dramatic death instead: the plane keeps flying for a
  few seconds, spinning or tumbling in an arc, maybe shedding a wing or trailing fire, then hits the
  ground. It must not feel the same every time: vary the outcome by what was hit, where on the plane,
  speed and angle (flat spin, tumbling, cartwheel along the ground, a long burning arc, a near-recovery
  that fails), and use the world's random numbers so no two look alike.
- **Tank wrecks and ways to die** (best built with the milestone 6 tanks, as 3D models): the wreck is
  the same model, damaged: scorched paint and soot, thrown track, lost road wheels, open hatches, a
  drooping or bent gun, mixed at random so no two wrecks look alike. Ways to die, by weapon and chance:
  - *Knocked out:* stops, smoke from the hatches; the crew **bail out** when they can (and can be
    strafed, or make it home).
  - *Brewed up:* burns for a while, ammo cooks off, leaves a scorched hulk.
  - *Catastrophic:* flame jet from the turret ring, the **turret is blown off**, spins through the air
    and lands upside down nearby (and can land on infantry, a tank or a low plane). The turret is now its own sprite
    layer (`<id>-turret.png`, pivot in `<id>.json`), ready to be thrown (owner, 2026-11-08).
  - *Mobility kill:* a thrown track; the tank is stuck but still alive and fighting.
  Per-tank chances (`turretTossChance`, burn chance) for 1943 flavour: Sherman brews up easily, Chi-Ha
  dies outright, Churchill usually just knocked out. Bombs and heavy shells make turret tosses likelier.
  Wrecks **stay the whole match** and keep smoking (the front line reads as a row of hulks); they don't
  block tanks but give **infantry cover**.

## Owner's notes (to discuss before building)

- **Should the roll affect flying?** Today it is visual only (the plane flies inverted the moment Shift
  is pressed). Maybe: no pitching mid-roll, a slight sink at knife-edge.

- **Animals.** Their blood and gore should reuse the soldiers' gore profile (src/render/gore.js).

## Ideas agreed for later

- **Weather:** wind (drifts planes, bullets and bombs; headwind on take-off), cloud layers to hide in,
  rain and storms (lightning, wet runway), fog over airfields and valleys, snow and icing; matching
  sound (rain on the canopy, delayed thunder, muffled inside cloud).
- **Map themes:** Finnish winter (lake ice you can land on but guns and bombs break, ice-road convoy,
  blizzards, skis), Sea (battleships with layered AA, destroyers, carriers as moving airfields,
  torpedoes, ditching, U-boats), Dam (Upkeep bouncing bomb: release window shown by converging
  spotlights, bounce physics, flood destroys the valley).
- **Co-op missions:** e.g. "Raid on Berlin": pilot plus gunners through night fighters, the searchlight
  belt and city flak to the bomb run.
- **Radar extras:** *Window* chaff (false echoes) as an unlock, jamming, radio plot calls.
- **Weapons catalogue:** rifle-calibre MGs, heavy MGs, 20 mm (Hispano, MG 151/20, ShVAK, Type 99),
  heavy cannon (MK 108, 37 mm, 40 mm Vickers S), rockets (RP-3, RS-82, HVAR, Wfr.Gr.21), bombs (GP,
  SD2 cluster, incendiary, Tallboy, torpedo, depth charge, Upkeep), gadgets (Schräge Musik, Jericho
  siren, drop tank, armour, self-sealing tanks).
- **Sound Lab load:** at page load the Lab asks for each audio file several times (about 230 requests for 80 files, and the browser logs ERR_INSUFFICIENT_RESOURCES); `ensure` in `src/audio/recordings.js` has no in-flight de-duplication. Harmless so far, but worth fixing.
