# Phase 20 and v1.0 Polish Plan

Drafted 2026-04-24 after `v0.14.0` (save/load) shipped. Each sub-slice ends in a tag-able commit; sub-slices a/b/c bundle into the minor version when the slice list is finished.

## Phase 20 — NPCs / dialogue / quests → v0.15.0

DS1 ships dialogue as `say` topic trees in `world/contentdb/templates/.../*.gas` and quest definitions in `world/contentdb/quests/*.gas`. Both hang off the existing GAS parser. The runtime pieces missing: a topic tree walker, a dialogue UI panel, a quest state machine, a journal screen, a vendor UI, and goal markers.

| Slice | Scope | Ship criterion |
|---|---|---|
| **20a** | Dialogue runtime + panel. Parse `say` topic trees. New `DialoguePanel` UI (DS1 layout: portrait + scrolling text + 1–N choice buttons). RMB on NPC opens panel; closes on `Esc`. | Edward at the Farmhouse opens a multi-line conversation with at least one branch. |
| **20b** | Quest data model + journal. `QuestStore` parses `quest.gas`. Per-quest state lives on `PlayerProgression` and persists in the save file. Quest journal screen (`L` key). Quest events on the message bus. | Accepting a quest from dialogue adds it to the journal; saving + reloading preserves it. |
| **20c** | NPC interaction wiring + goal markers. RMB on a `say`-tree actor opens dialogue (vs. attack default for hostiles). Quest objectives that name an actor or region get a minimap waypoint + screen-edge arrow. Edward's opening goblin-clear quest closes the loop. | Opening DS1 quest is playable end-to-end inside `fh_r1`. |
| **20d** | Vendor trade UI. Buy/sell panel (two grids + gold counter + price formula from templates). Player gold pile, transactions debit/credit. | Norick at the Farmhouse sells a sword for gold the player earned. |

**Tag at the end of 20d:** `v0.15.0`.

## Phase 21 — Content integration + v1.0 polish → v1.0

Stop adding systems; harden, broaden, and balance what exists. Each sub-slice has a defined pass and a measurable end state.

| Slice | Scope | Ship criterion |
|---|---|---|
| **21a** | Region-bulk load. Walk all ~150 shipped regions through the loader in CI; fix any SNO/AGP/ASP variants that choke. Streaming pass (pre-load ring around player, evict beyond). | Farmhouse → Wesrin Cross → Glitterdelve transition with no hang. |
| **21b** | Performance pass. Startup budget under 2s to `fh_r1`; per-frame budget under 8ms at 1080p w/ 200 actors. Allocation audit. GC pause profiler hooked into `--diag`. | Budget table met. |
| **21c** | Balance + bug bash. Compare XP/HP/damage/mana curves against DS1 source numbers (`formulas.gas`). Playtest Farmhouse → Castle Ehb. Fix every breaker; log cosmetic misses. | Main quest walkthrough completes without a save-quit-reload workaround. |
| **21d** | Settings UI + installer polish. Options screen (resolution, audio mix, key rebind, sliders). First-run game-data path picker (GOG / Steam / disc). Save schema lock-in declared stable. | Zero-config first launch on a clean machine with a valid DS1 install. |
| **21e** | `v1.0` release. Final round of bug closure, README/wiki refresh for general-audience readers, signed release artifact. | `v1.0` tagged + GitHub release published. |

## Operating rules during 20 + 21

- **One sub-slice per session** at the established cadence — don't merge 20a and 20b into one push. Small slices are review-able.
- **Phase boundary protocol unchanged**: commit → review → fold findings → push → tag.
- **Don't gold-plate.** If a sub-slice's "ship" line is met, stop and commit. New ideas go in the roadmap, not the current commit.
- **Save schema is a public contract from `v0.14.0` onward.** Bumping `CurrentSchemaVersion` requires a migration path in `SaveStore.Load`, not a refusal-to-load.

## Deferred past v1.0

Multiplayer, *Legends of Aranna*, mod loader, launcher integration. Out of scope until v1.0 ships.
