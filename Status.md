# Status

**Latest milestone tag:** `v0.15.0`. **`main` is well ahead of it** — a ~104-commit run (Phases 25–27) landed shops, the full spell universe, the party & companion system, the Field Commands panel, an authentic in-game options menu, a scripted intro, and interactive doors, all awaiting the next milestone tag.

**Early development — not finished software.** A lot is playable, but there's still a long way to go before a full Farmhouse → Castle Ehb playthrough. Published builds are development milestones, not a v1.0 candidate. Every claim below is backed by a headless `siegefx` audit — see [Receipts](Receipts).

## Where it is now

The Farmboy spawns in `fh_r1` off a double-clickable single-file `.exe` (Microsoft splash → GPG splash → animated logo → seven-button main menu → a scripted intro sequence → in-game). Click-to-move and click-to-attack route through the live nav mesh, including cross-region seams into basements, cellars, caves, and dungeons — and DS1's Sims-style **cutaway fade** now hides the structure above you when you descend. Equipped weapons render and animate on the hand bone; the HUD draws DS1 bitmap-font text with HP/MP bars, a rotating compass, and a quest tracker.

You can **recruit companions** through their authored conversation, kit them out on a per-companion **character sheet** (paper doll + backpack), and send the party through **six DS1 formations** from the **Field Commands** panel; followers fight with their own gear and path anywhere the player can. Enemies come in **melee, ranged, and spellcasting** flavors, arrive from template-defined **spawners**, raise **pack alerts**, and walk authored **patrol routes**. Casts fire the **full authored spell universe** through DS1's own sfx-script VM. Vendors stock and trade from template data; quests journal and persist; barrels shatter into per-material debris and drop authored loot; `F5`/`F9` quicksave/quickload restore the world losslessly; 131 mp3 tracks stream with mood-driven battle-track flips.

## What works

| Subsystem | State |
|---|---|
| Tank reader (`.dsres` / `.dsmap`) | List + extract |
| Texture pipeline (`.raw` → bitmap) | Working |
| GAS parser | Hierarchical templates + configs |
| Static meshes (`.sno` terrain, `.asp` mesh) | On screen |
| World streaming | Walk across connected SNO nodes; cross-region seams from `nodes.gas` + `stitch_helper.gas` wired into NavMesh adjacency |
| Underground cutaway (SC-FADE-GROUPS) | DS1-correct `fade_nodes` — Sims-style upper-layer hide on basement/cellar descent. Render fade is whole-snode, nav fade is per-lnode (see [Architecture](Architecture)) |
| Skeletal animation (`.prs`) | 1,962/1,962 shipped files parse; full per-actor chore dictionary (avg 5.99 clips/actor) |
| Skrit VM | Interprets shipped `.skrit` |
| Sfx-script VM (Phase 23) | Full SiegeFX Appendix-A parameter set on a deterministic timeline; committed goldens + offscreen filmstrip renderer |
| Actor system + GAS spawn | 181 actors per region across 17 archetypes |
| Mob AI (SC-MOB-*) | Attack modes (melee / ranged / caster), template-defined generators/spawners, pack alerts, `command.gas` patrol routes, authored perception + swing cadence |
| Pathfinding + nav | Funnel-smoothed A* on SNO walkable surfaces; per-actor `NavTraversal` (land / water / lf gate) |
| Combat + stats | HP/MP/armor from templates; melee + ranged + spell damage; loot drops |
| Player character + input | LMB move / attack, RMB talk; camera follow; clickable doors |
| **Party & companions (Phases 26–27)** | Conversation-driven recruitment; followers fight with their own gear and trail the leader through **six `formations.gas` formations**; no friendly-fire on party members |
| **Field Commands panel** | Orders (attack / movement / target) + formation radio group + follow toggle, in authentic DS1 chrome |
| **Per-companion character sheet** | Paper doll + backpack per companion, tiled beside the player's; live combat refresh on equip; class title + portrait |
| Inventory + items | Grid inventory, equip slots, pickup, in-world pcontent |
| Spells | 231-template universe; two-slot hotbar, mana / cooldowns, per-element tinting (fireball orange, iceshard cyan, zap blue), 3D positional cast audio |
| Vendors / shops (Phase 25) | Resolve from template data; trade opens in-world; stock + pricing audited |
| Quests | DS1-authentic journal screen + always-on HUD tracker; canonical text from `quests.gas` (typos preserved); persist across saves. Audit `siegefx quests audit World.dsmap`: 32 rows / 29 dialogue-covered / 0 MISSING / 3 expected ORPHAN |
| Doors | Click-to-open (not proximity), hinge-accurate swing on the authored `.asp` hinge, positional open cue |
| Compass (SC-COMPASS) | Rotating dial spec'd from `config/compass.gas`, with hide/show cover |
| Water + waterfall animation (SC-TSD-ANIM) | Data-driven from per-texture TSD `.gas` sidecars (3,318 records); frame-cycle rivers + multi-layer foam recipes, two-pass draw + `glPolygonOffset` to beat depth-fighting (`siegefx tsd dump`) |
| Breakable props (SC-BARREL) | 1,850 placements / 1,429 with pcontent / 9,402 frag entries / 199 templates with resolved break sounds across 81 regions |
| Cinematics (SC-NIS) | Non-interactive-sequence engine; scripted opening with storyteller narration |
| UI / HUD | Bitmap font, HP/MP bars, always-on data bar, inventory, in-game (Escape) menu |
| Options menu | Video / Audio / Input / Game tabs in authentic DS1 common-control chrome; audio applies live |
| Character creator | Gender / head / face / hair / shirt / pants over a live 3D preview; round-trips through save |
| XP / leveling | Per-damage XP + kill bonus, auto-grow STR/DEX/INT |
| Audio + music | OpenAL Soft 3D positional cues; 131 mp3 tracks via NLayer with mood-driven `standard`↔`battle` flips (3s disengage), sample-continuous looping |
| Save / load | F5/F9 quicksave; JSON schema, atomic write, schema-versioned |

## What's queued

- **The end-to-end campaign** — a full Farmhouse → Castle Ehb playthrough is the near-term target.
- **Weather** — DS1's region-scripted weather (rain / effects for authored areas) is not yet implemented.
- **Level-up feedback** — the spinning skill-book flourish over the player's head on a skill level-up.
- **Combat balance** — ongoing tuning as the caster / ranged / pack systems settle.

## What's deferred past v1.0

Multiplayer, the *Legends of Aranna* expansion, mod loader, and launcher integration — out of scope until v1.0 ships.
