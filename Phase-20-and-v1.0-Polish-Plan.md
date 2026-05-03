# Phase 20 and v1.0 Polish Plan

Drafted 2026-04-24 after `v0.14.0` (save/load) shipped. Each sub-slice ends in a tag-able commit; sub-slices a/b/c bundle into the minor version when the slice list is finished.

## Phase 20 — NPCs / dialogue / quests → v0.15.0 — SHIPPED

Tagged at `v0.15.0` (commit `9e91493`). DS1 ships dialogue as `say` topic trees in `world/contentdb/templates/.../*.gas` and quest definitions in `world/contentdb/quests/*.gas`. Both hang off the existing GAS parser. Slices 20a–20d landed dialogue runtime + panel, quest journal + persistence, NPC interaction + goal markers, and vendor trade UI; the table below is preserved as history.

| Slice | Scope | Ship criterion |
|---|---|---|
| **20a** | Dialogue runtime + panel. Parse `say` topic trees. New `DialoguePanel` UI (DS1 layout: portrait + scrolling text + 1–N choice buttons). RMB on NPC opens panel; closes on `Esc`. | Edward at the Farmhouse opens a multi-line conversation with at least one branch. |
| **20b** | Quest data model + journal. `QuestStore` parses `quest.gas`. Per-quest state lives on `PlayerProgression` and persists in the save file. Quest journal screen (`L` key). Quest events on the message bus. | Accepting a quest from dialogue adds it to the journal; saving + reloading preserves it. |
| **20c** | NPC interaction wiring + goal markers. RMB on a `say`-tree actor opens dialogue (vs. attack default for hostiles). Quest objectives that name an actor or region get a minimap waypoint + screen-edge arrow. Edward's opening goblin-clear quest closes the loop. | Opening DS1 quest is playable end-to-end inside `fh_r1`. |
| **20d** | Vendor trade UI. Buy/sell panel (two grids + gold counter + price formula from templates). Player gold pile, transactions debit/credit. | Norick at the Farmhouse sells a sword for gold the player earned. |

**Tag at the end of 20d:** `v0.15.0`.

## Phase 21 — Content integration + v1.0 polish → v1.0

Stop adding systems; harden, broaden, and balance what exists. The slice list grew during execution as the spell-VFX work splintered.

### Shipped during Phase 21
- **21a** — Region-bulk load (full-asset region load-fuzz CLI, neighbor terrain preload, rolling preload as the player walks).
- **21b** — Performance pass (`--diag` mode, zero-alloc render hot path, `Span<Matrix4x4>` skinning overloads, per-frame scratch buffers).
- **21c** — Texture / asset coverage (NPC textures + static-prop layer, alpha-cutout foliage, 50,680 placements / 81 regions / 100% textured).
- **21d-2a-i…viii / ix-xii** — equipment composition, hero variants, character creator, audio wiring (`MoodStore`, `SedStore`, GUI cue triplet, mood-driven ambient bed mixer).
- **SC-SPELL-VFX-1/2/3 + AUDIT** — native spell rendering via `SfxRuntime`; `siegefx spells visual-audit` headless verifier; flurry / fireb / cylinder / sray / charge / polygonalexplosion / spe primitives; synthetic-catalog fallback.
- **SC-SPELL-VFX-MOTION-HANDLE** — orbiter / trackball / lightsource / curve with parent-child motion linkage.
- **SC-SPELL-VISUAL-A/B/C/D/E** — real cylinder ground-rings, sray streaks, fireb cones, additive Glow halo, and proper `sfx attach` / `rat` / `offset_bone` / `direction` dispatch.

### Open slices (gates to v1.0)

| Slice | Scope | Ship criterion |
|---|---|---|
| **21d-2a-x** | Farmhouse → Castle Ehb playtest. Eyes-on the multi-region main-quest path. | Walkthrough completes without a save-quit-reload workaround. |
| **SC-SPELL-VISUAL-F** | Per-bone resolution. `@weapon_bone` / `@kill_bone` / `@body_anterior` / `@head` look up real bones, not WeaponBonePos. | Emitter anchors land on the authored bone, not a single fallback. |
| **SC-SPELL-VISUAL-G** | `waitfor` + collision. Async runtime gate so the 16 trackball-flight spells fire their post-flight impact bursts. | The PARTIAL-tagged spells in the audit flip to COVERED once impact lands. |
| **SC-SPELL-VISUAL-H** | Per-script texture honoring. Each emitter binds its own `texture(b_sfx_*)` instead of falling back to defaults. | Audit's per-texture rollup matches DS1 author intent. |
| **SC-INV-B / SC-SPELL-A** | Wire `CharacterPanel` and `SpellBookPanel` under the dock arrows next to the inventory toggle. | Both panels open from gameplay; spellbook display reads live state. |
| **SC-SCROLL D–G** | Scroll ↔ spellbook drag flow + save-schema v6 bump. | Picked-up spell scrolls auto-add to spellbook; drag-from spellbook materializes the scroll on the cursor. |
| **21e** | Settings UI + installer polish (options screen, first-run data-path picker, save-schema lock-in). | Zero-config first launch on a clean machine with a valid DS1 install. |
| **21f** | `v1.0` release. Final bug closure, README/wiki refresh, signed release artifact. | `v1.0` tagged + GitHub release published. |

## Operating rules during 20 + 21

- **One sub-slice per session** at the established cadence — don't merge 20a and 20b into one push. Small slices are review-able.
- **Phase boundary protocol unchanged**: commit → review → fold findings → push → tag.
- **Don't gold-plate.** If a sub-slice's "ship" line is met, stop and commit. New ideas go in the roadmap, not the current commit.
- **Save schema is a public contract from `v0.14.0` onward.** Bumping `CurrentSchemaVersion` requires a migration path in `SaveStore.Load`, not a refusal-to-load.

## Deferred past v1.0

Multiplayer, *Legends of Aranna*, mod loader, launcher integration. Out of scope until v1.0 ships.
