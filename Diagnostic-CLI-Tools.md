# Diagnostic CLI Tools (`siegefx`)

SiegeFX ships with a single CLI binary, `siegefx`, that's grown into a fairly serious **Dungeon Siege editor / inspector / verifier**. Every phase of the reimplementation needed receipts — "did the parser actually understand this file?", "does this template roll the loot tier we think it does?", "does the trigger matrix fire when the party walks in?" — and rather than write throwaway scripts, those receipts hardened into reusable subcommands. Most of them work directly on shipped DS1 tank files (`.dsres`, `.dsmap`), so they're equally useful for **modders, expansion authors, and people building a new game on Dungeon Siege data**.

This page explains what each tool does, why it exists, and what its output looks like. It's intentionally long — every command on this page was written to answer a specific real-world question while building SiegeFX, and that context tells you when to reach for which tool.

> **Run it.** `src/SiegeFX.Tools/bin/Release/net10.0/siegefx <command> ...` (`siegefx.exe` on Windows). The repo's `test-all.bat` / `test-all.sh` driver stitches dozens of these together as a regression harness — read it for canonical examples.
>
> **Path note (MSYS / Git Bash):** prefix the command with `MSYS_NO_PATHCONV=1` (or `MSYS2_ARG_CONV_EXCL='*'`) when you pass region paths beginning with `/world/...`. Without it, MSYS rewrites the slash and the tool reports "0 actors / 0 placements" because the lookup goes against `/C:/Program Files/Git/world/...`.

## Why this lives in the SiegeFX repo, not its own

The CLI is ~6,500 lines in one `Program.cs` plus the SiegeFX.Core asset readers it shares with the engine. Almost every receipt it produces is something the engine itself relies on — the runtime and the CLI parse the same `[instance_triggers]` matrix, walk the same SNO door graph, roll the same `pcontent` rarity tiers. Splitting them would mean maintaining the format readers in two places, which is exactly the bug pattern the receipts exist to catch. When v1.0 ships, the plan is to break the binary out into a `tools/` folder under the release as **Dungeon Siege Editor Tools** — same code, friendlier packaging.

---

## File-format inspectors

These take a single file (or a single tank-relative path) and tell you what's inside. They're the lowest level — when something further up the stack misbehaves, drop down here and verify the bytes.

### `siegefx tank <info|list|extract|fuzz>`
DS1's tank files (`.dsres`, `.dsmap`) are a bespoke compressed archive. This subcommand wraps the reader.
- **info** `<tank>` — header stats: chunk count, total bytes, compression ratio.
- **list** `<tank> [--prefix=PATH] [--ext=.EXT]` — every file inside, with size and compression mode. The prefix/ext filters are essential for `Logic.dsres` (~30k entries).
- **extract** `<tank> <resource-path> [dest-file]` — pull one file out to disk. Use this to inspect a single `.gas` / `.asp` / `.raw` without writing your own reader.
- **fuzz** `<tank>` — open every file inside the tank, decompress, and verify it round-trips. Catches checksum drift after copies / partial downloads.

### `siegefx raw <info|decode|fuzz>`
DS1 textures are `.raw` files (paletted or RGBA, often with mipmaps). The decoder handles both single-surface and multi-surface (`--all`) extraction to PNG.
- **info** — header, surface count, format, mip pyramid.
- **decode** `<file.raw> [out.png] [--surface N] [--all]` — write PNG. **Note:** DS1 stores `.raw` data **bottom-up**; if you're sampling these textures into a top-down screen target, flip V on the way in or your text and UI come out upside-down.
- **fuzz** `<tank>` — decode every `.raw` in the tank; reports per-format counts and any decode failures.

### `siegefx asp <info|skeleton|fuzz|subset-fuzz|subsets|trace-pose|uv-by-bone>`
`.asp` is the skinned-mesh format: bones, vertices, subsets, UVs, weights. Probably the most diagnostic-rich format in DS1 because so much render correctness lives in subset/bone bindings.
- **info** — overall stats.
- **skeleton** — bone tree dump.
- **subsets** — per-subset triangle count, material, texture slot.
- **trace-pose** `<file.asp> [prs-file] [time-frac]` — apply a PRS animation at a specific time-fraction and dump the resulting bone matrices. The receipt that proved the F1-F4 grip prerotation defaults landed correctly. **Standing rule:** before editing any HUD rect / PRS / UV math, run trace-pose on the affected chrome's ASP at the relevant state-PRS time first; bind-pose extents lie about where animated subsets actually land. See [Engine Quirks and Stumbles](Engine-Quirks-and-Stumbles#siegefx-asp-trace-pose-first-then-edit-chrome--ui-rects).
- **uv-by-bone** — group UVs by which bone influences them. This is the receipt for catching "subset-N uses bone-K but its UVs sit in the body texture" misbindings.
- **fuzz / subset-fuzz** — open every `.asp` in the tank and verify parse + subset bindings.

### `siegefx sno <info|nav|fuzz>`
SNO is the static-mesh / terrain-tile format with door connections and walkable surfaces.
- **info** `<file.sno> [--trace]` — header, vertex/triangle counts, doors, hot-spots. Trace mode dumps every connection.
- **nav** — walkable triangle dump (the navmesh side of the tile).
- **fuzz** `<tank>` — parse every SNO; this is the tool that caught the `general_connection_section.center` v6.2/v6.3 gate and the doors/spots disk-order swap that had been silently corrupting nav for 4 regions.

### `siegefx prs <info|sample|compare|fuzz>`
PRS is the animation format (positions, rotations, scales — keyframed).
- **info** — channels, keyframe count, version.
- **sample** `<file.prs> [time-fraction]` — bone transforms at one instant.
- **compare** `<a.prs> <b.prs> [threshold]` — diff two animations frame-by-frame; the receipt for "does my retargeted animation reproduce the original?".
- **fuzz** — parse every PRS in a tank. Currently still flags v0x202 files as best-effort.

### `siegefx anim <pose|fuzz>`
Glue layer that combines an `.asp` skeleton with a `.prs` clip and outputs the resulting per-bone matrices at a specific time. The "is this skeleton+animation pair bound correctly?" receipt.

### `siegefx gas <info|dump|fuzz>`
GAS is DS1's hierarchical config language (templates, regions, formulas, UI layouts — almost everything outside binary assets is GAS).
- **info** — token / node counts.
- **dump** — pretty-print the parsed tree.
- **fuzz** — parse every `.gas` in a tank; catches edge cases in the tokenizer (the `aspect:model = X;` flat shorthand was found this way).

### `siegefx tsd dump <Terrain.dsres> [--name=NAME]`
TSD (Texture Stage Descriptor) sidecars author DS1's water + waterfall animation, frame-by-frame. Every renderable terrain texture has a `.gas` next to its `.raw` declaring 1–2 stages of fixed-function pipeline state — layer textures, frame-cycle counts, per-second u/v shift, colorop. The CLI parses every `art/bitmaps/terrain/**.gas` in the tank, indexes by record name, and prints a summary plus sample records (filterable by `--name=substring`). Used to verify the `TsdStore` parser sees the recipes DS1 ships:

```
TSD records parsed:    3318
  multi-layer (l2):    168       # waterfalls game-wide
  frame-cycle (l1>1):  14        # river surface variants
  layer1 has scroll:   45
  layer2 has scroll:   143

[b_t_grs01_wheelfallstatic-01]
  layer1: textures=1 (b_t_grs01_wheelfallstatic-01) op=Modulate
  layer2: textures=1 (b_t_grs01_rvr_dynamic) v/s=0.5 op=Modulate2x

[b_t_dc01_rvr_water-2a-1]
  layer1: textures=4 (b_t_dc01_rvr_water-2a-1 .. b_t_dc01_rvr_water-2a-4) spf=0.15
```

---

## Region & world investigation

These work on the `.dsmap` (regions) and `Terrain.dsres` (SNO tiles) files.

### `siegefx region info <map-tank> <region-path>`
Shapes of the region: tile count, actor count, special.gas count.

### `siegefx region layout <map-tank> <terrain-tank> <region-path>`
Solve the SNO tile arrangement and report adjacency. `region layout-fuzz` runs the layout solver against every region in the world; `region layout-diag` gives a per-region adjacency dump.

### `siegefx region neighbors <map-tank> <terrain-tank> <region-path>`
For every door in this region, report which region/tile it leads to.

### `siegefx region nav <map-tank> <terrain-tank> <region-path>`
Build the navmesh for one region and print summary stats (floor / water / door triangles, total area). `region nav-fuzz` runs this against every region.

### `siegefx region nav-components <map-tank> <terrain-tank> <region-path|all> [--top=N]`
Connectivity audit. Reports how many disjoint walkable components the navmesh has and what percent of triangles are in the biggest one. Used to find stranded nav islands (small unreachable platforms).

### `siegefx region path <map-tank> <terrain-tank> <region-path> <x1,y1,z1> <x2,y2,z2> [--water=<cost-mul>]`
A* a path from point A to point B and report the route. The `--water=N` flag changes the cost multiplier for water tiles — `--water=4` is land-preferring, `--water=0.25` swims.

### `siegefx region path-fuzz <map-tank> <terrain-tank>`
Random A* probes across every region in the world. Catches regressions that only show up on specific topology.

### `siegefx region path-bench <map-tank> <terrain-tank> <region-path> [probes]`
Microbenchmark: time N pathfinder probes against one region. The receipt for the SortedSet→binary-min-heap A* rewrite (504µs → 247µs over 173-tri paths in fh_r1).

### `siegefx region layout-diag <map-tank> <terrain-tank> <region-path> [--all]`
Per-region adjacency dump: every door, every connection, every neighbor. The deeper sister of `region neighbors` — used when a tile-stitch failure needs character-by-character inspection.

### `siegefx region follow <map-tank> <terrain-tank> <region-path> <x1,y1,z1> <x2,y2,z2> [speed] [ticks] [--water=N]`
Run the actual NavFollower (funnel-smoothed) over a path and print the per-tick position trace. The receipt for "does the follower hug corners or cut them?".

### `siegefx region actors <map-tank> <region-path>`
Every `[t:T,n:SCID]` placement in `actor.gas` for one region. The cleanest way to see what entities a region authors.

### `siegefx region spawn <map-tank> <logic-tank> <objects-tank> <region-path> [--ticks=N] [--broadcast=NAME]`
**The big actor-system end-to-end receipt.** Spawn every actor in a region, run their skrits for N ticks at 20 Hz, post optional world-message broadcasts, and report tallies: how many actors entered each skrit state, which clip indices they picked, how many bus messages were posted vs. delivered. This is how Phase 10 was verified: 181/181 actors enter `LoopForever$` and pick clip #0 (`chore_default`).

### `siegefx region spawn-probe <map-tank> <logic-tank> <objects-tank> <region-path>`
Smaller sister of `spawn` — does one tick, reports per-template spawn success.

### `siegefx region prop-textures <map-tank> <logic-tank> <objects-tank> <region-path> [--terrain=PATH] [--top=N] [--list-misses]`
For every prop in the region, resolve its texture chain and report any missing slots. Catches "actor renders untextured because its template references a `.raw` that isn't in any tank we loaded."

### `siegefx region actor-coverage <map-tank> <logic-tank> <objects-tank> <region-path|all>`
World-scale version: sweep every region and report texture coverage as a percentage. The receipt for "all 7,252 actors across 81 regions resolve cleanly."

### `siegefx region triggers <map-tank> <logic-tank> <region-path>`
**The trigger-system end-to-end receipt.** Parses `[instance_triggers]` matrices from `special.gas`, prints per-template counts, condition-verb tallies, action-verb tallies, occupants-group authors, when-false deferred-action count, then runs **two ticks**: a synthetic "dry-tick" against an empty world (smoke test that the dispatcher walks every row without throwing) and a **trip-tick** that places a synthetic party member at a chosen placement and walks arrive→depart, reporting `arrive-fires`, `depart-fires`, `when_false`, `entered`, `left` — runtime proof the matrix actually dispatches.
- The picker prefers a placement whose row pairs `when_false` with a `party_member_within_*` condition (so the falling edge can fire); falls back to an occupants-group producer; falls back to any matrix-bearing placement.
- This is the tool that caught the `flip_flop`-toggles-IsActive misinterpretation: when the trip-tick reports `arrive-fires=47, depart-fires=0, when_false=0`, the runtime is silencing the row before the falling edge.

### `siegefx world layout <map-tank> <terrain-tank> [root-region]`
Cross-region layout solve from a starting region. The receipt for "does the world stitch together correctly across all 81 regions?".

### `siegefx region fuzz <map-tank>` / `region load-fuzz <map-tank> <terrain-tank>`
Bulk regression sweeps — open every region, parse every actor/special, run every load path. These are the test-all.bat workhorses.

---

## Skrit (the DS1 game-script VM)

DS1 ships ~600 `.skrit` files (state machines compiled to a stack VM). SiegeFX has its own clean-room interpreter; these tools verify each stage of the compile pipeline.

- **skrit tokens** `<file.skrit>` — lexer dump.
- **skrit parse** `<file.skrit>` — AST dump.
- **skrit bind** — name resolution.
- **skrit compile** — bytecode dump.
- **skrit run** `<file.skrit> <chunk> [globalName=intVal ...]` — execute a single chunk in isolation. Set globals on the command line.
- **skrit tick** `<file.skrit> [--ticks=N] [--seed=S] [--subanims=N] [--event=Name ...]` — run as if the actor host were ticking it, post events, dump state transitions.
- **skrit fuzz** `[--stage=lex|parse|bind|compile] <tank.dsres>` — run the chosen stage against every skrit in the tank. The receipt for "the VM accepts every shipped script."

---

## Templates, stats, combat, loot

DS1's gameplay numbers are template-driven. These tools let you query the templates without launching the engine.

### `siegefx templates list <tank> [--prefix=P] [--tag=T]`
Filter the template tree.

### `siegefx templates show <tank> <name>`
Pretty-printed template.

### `siegefx templates stats <tank> <name>`
HP, mana, regen rates, damage, defense — derived through the same formula chain the runtime uses.

### `siegefx templates combat <tank> <attacker> <target> [--duels=N] [--seed=K]`
Run N simulated duels between two templates and print outcomes. The receipt for combat-balance changes — drop a number, run 10,000 duels, see how the win rate moves.

### `siegefx templates loot <tank> <name> [--rolls=N] [--seed=K]`
Roll a chest's contents N times. The receipt for `pcontent` correctness.

### `siegefx pcontent dump <tank> [--spec=#class/lo-hi] [--rolls=N] [--seed=K] [--class=X]`
Direct `pcontent` query: roll the wildcard spec by hand. `#armor/-rare(1)/28-80` rolls only rare-tier armor in band 28-80; `#*/-unique(2)/175-286` rolls power-band 175-286 unique items. The first published verifier of DS1's rarity-band syntax.

### `siegefx templates resolve-textures <logic-tank> <objects-tank> <terrain-tank> <template-name>`
Walk a template's render chain and resolve every texture slot. Useful for checking custom hero variants. The first arg must be `Logic.dsres` (template tree) — passing a different tank silently misses the template lookup.

### `siegefx templates equipment-audit <logic-tank> <objects-tank> <player-template> [--terrain=PATH]`
Boot a hero, equip every shipped item one at a time, verify it attaches to the right bone with the right texture and doesn't crash the rig.

### `siegefx templates hero-variants <objects-tank>`
Dump the hash-keyed variant table the hero creator uses.

---

## Formulas, balance, spells, audio, mood, UI, animation

### `siegefx formulas dump <Logic.dsres>`
Print every constant from `formulas.gas` (XP curves, regen rates, attack speeds — the gameplay knobs). Phase 16 leveling reads these directly through `FormulasStore` instead of hardcoding numbers.

### `siegefx balance curve <Logic.dsres> [--max-level=N] [--skill=melee|ranged|nature|combat|all] [--start=str,dex,int]`
Project the level/HP/MP/damage curve up to level N for a given skill spec. The receipt for "are leveling rewards monotone?".

### `siegefx spells <dump|show|elements|eval|survey|visual-audit> <Logic.dsres> ...`
- **dump / show** — every shipped spell + its parameters at a given magic level.
- **elements** — bucket every offensive spell by element (fire / ice / lightning / acid / death / holy / generic).
- **eval / survey** — exercise the SpellExpr math evaluator without standing up a full cast.
- **visual-audit** [--verbose] [--filter=NAME] [--only-uncovered] — read every spell's compiled cast effect-script and report a per-spell verdict (COVERED / PARTIAL / UNCOVERED) plus the catalog-wide tally of effect primitives, unhandled verbs, and texture references. Drives the spell-VFX work plan from data instead of one-spell-at-a-time playtesting. See **[Auditing the Spell Catalog](Auditing-the-Spell-Catalog)** for the layman walk-through and what we found.

### `siegefx sfx <list|show|parse|run> <Logic.dsres> ...`
DS1 ships its particle/spell visuals as `sfx_script` blocks under `world/global/effects/`. These tools wrap the `SfxScriptStore` reader and the `SfxRuntime` VM.
- **list** `<Logic.dsres> [--prefix=NAME]` — every shipped sfx_script with its source path; `--prefix` filters by name.
- **show** `<Logic.dsres> <script-name>` — pretty-print one script body (the source the compiler eats).
- **parse** `<Logic.dsres> <script-name>` — compile the script through `SfxRuntime` and dump the resulting IR.
- **run** `<Logic.dsres> <script-name> [--ticks=N]` — tick the script headlessly through a counting `IParticleSink` stub for N ticks; reports per-primitive spawn counts (fire, smoke, steam, glow, spark, lightning, projectile, cylinder, sray, fireb). The receipt for "did the VM dispatch what the audit said it would?" without standing up GL.

### `siegefx audio <coverage|sed-list> <Sound.dsres>`
- **coverage** [--list-orphan-categories] [--list-unwired=PREFIX] — which audio cues are wired into the runtime, which categories are orphaned. The receipt for the audio backlog.
- **sed-list** — every shipped `sed` (sound effect descriptor); filters by prefix, alias, rate-only.

### `siegefx mood list <Logic.dsres> [--map=NAME] [--with-bed] [--regions]`
Mood definitions (audio + ambient lighting per region/area).

### `siegefx ui mesh-info <Objects.dsres> <mesh-basename>`
UI-mesh subset and bone breakdown — the receipt for chrome / character-creator authenticity.

---

## How to use these for modding / new games on DS data

1. **Adding new ROMs / new content to existing DS1?** Run `siegefx region triggers` against your modded `special.gas` to confirm your trigger matrix parses and dispatches before you load it in-game. Run `siegefx pcontent dump --spec=...` against your modded loot table to verify rarity rolls. Run `siegefx templates combat` to balance new monster stats.
2. **Building an expansion that adds a region?** Drop your new SNO tile through `siegefx sno fuzz` first. Then `siegefx region nav` to confirm the navmesh is connected (`region nav-components` will tell you if you've authored stranded islands). Then `siegefx region triggers` to check triggers.
3. **Building a new game on top of the DS1 file formats?** Every reader in SiegeFX.Core is reachable from the CLI, so you can experiment with the formats without writing a viewer. The `fuzz` variants are the cheapest way to confirm your authoring pipeline produces files the readers accept.
4. **Reverse-engineering further?** When you find an asset that the readers don't fully understand (PRS v0x202 is the current example), the `info` command will report what it parsed and where it stopped. That delta is exactly what a `fuzz` failure looks like — perfect starting point for a fix.

---

## Future packaging

When SiegeFX hits v1.0, the plan is to ship `siegefx.exe` (or the .NET cross-platform DLL) bundled in a **`tools/`** folder of the release as **"Dungeon Siege Editor Tools"** — the binary stays the same, but the discoverability improves. Until then, build from source: `dotnet build SiegeFX.sln -c Release` and look in `src/SiegeFX.Tools/bin/Release/net11.0/`.

If you're using these tools for a project of your own, [open an issue](https://github.com/codingncaffeine/SiegeFX/issues) — we'd love to know what you're building, and the answer to "should we add a flag for X?" is usually yes.
