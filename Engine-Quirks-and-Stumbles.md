# Engine Quirks and Stumbles

A running journal of things that surprised us — DS1 internals, .NET interop, file-format edge cases, and the occasional rake we stepped on twice. Each entry is structured the same way: **What happened**, **Why**, **Fix**. New entries go at the bottom of their section so you can read top-to-bottom in chronological discovery order.

If you fix a non-obvious bug, **add the entry here before you close the PR**. The next person to brush up against the same code should find it.

## Table of contents
- [Asset format quirks](#asset-format-quirks)
- [Engine constants that aren't where you'd think](#engine-constants-that-arent-where-youd-think)
- [Actor / combat / progression](#actor--combat--progression)
- [Audio](#audio)
- [Save / load](#save--load)
- [.NET / interop](#net--interop)
- [Process & workflow](#process--workflow)

---

## Asset format quirks

### `.raw` textures are bottom-up
**What happened.** First HUD pass with bitmap-font glyphs rendered every line of text upside down. Looked like a Y-flip in the renderer, but every other texture (terrain, ASP meshes) was right-side up.

**Why.** DS1's `.raw` format stores rows bottom-to-top — common for the OpenGL-era pipelines GPG was used to. The mesh path happened to work because we sample with flipped V coords for those meshes; the bitmap-font path didn't.

**Fix.** Flip V on screen-down rendering paths (HUD, inventory icons, anything UI). The mesh path stays as-is. Memory: `project_siegefx_raw_bottomup`.

### GAS parser must accept `[[ ... ]]` even before we run it
**What happened.** GAS files for spells contain `[[ effect_script ]]` blocks. Early parser would barf on the unexpected `[[`.

**Why.** DS1 splices runtime effect scripts inline using `[[ ... ]]`. The parser has to tolerate them as opaque text long before the runtime knows what to do with the contents.

**Fix.** Treat `[[ ... ]]` as a literal token that round-trips through the AST untouched. Phase 16 picks them apart at execution time.

---

## Engine constants that aren't where you'd think

### `max_life` in actor templates is a static placeholder, not the truth
**What happened.** Spawned a `gremal` (DS1's smallest enemy) and it had ~85 HP — turning a one-hit kill into a slog.

**Why.** DS1 derives MaxLife per actor from a STR-based curve at spawn. The `max_life` field in the template is a *static* value used only for some special-case actors; for everything else it's effectively ignored.

**Fix.** Always recompute MaxLife (and MaxMana) from the formulas in `formulas.gas` at spawn time. The gremal's nominal 1 HP is the canary — if a fresh-spawn gremal isn't a one-tap, the formula path is wrong. Memory: `project_siegefx_max_life_formula` and `project_siegefx_formulas_gas`.

### Multiclass is universal — every PC has a mana pool
**What happened.** Almost wired the player as "fighter has no mana, mage has no STR auto-grow."

**Why.** DS1 has no classes. Every PC has all four skills (Melee, Ranged, Nature magic, Combat magic) and a single XP pool that's attributed to whichever skill earned it. The "class" you see in the manual is a starting kit, not a role lock.

**Fix.** PCs always carry a mana pool and full attribute trio. Skill kind is a runtime tag on each XP award, not a character class. Memory: `project_dungeonsiege_mechanics`.

### `formulas.gas` is canonical — don't hardcode
**What happened.** Hardcoded the XP-per-level table for the prototype, then ran into "level 7 takes way too long" reports.

**Why.** DS1 ships its leveling table, attribute curves, regen rates, and damage modifiers in `world/global/formulas.gas`. Tweaks across the lifetime of the game live there.

**Fix.** Load from `FormulasStore` rather than constants. Memory: `project_siegefx_formulas_gas`.

### UI authenticity comes from `art_mapping.gas`, not invention
**What happened.** First HUD layout pass placed the spellbar where it "felt right" — wrong location, wrong scale.

**Why.** DS1's HUD coords / textures are wired through `/ui/interfaces/backend/art_mapping.gas`. The original layout is *in the game data*; you don't have to re-invent it.

**Fix.** Read `art_mapping.gas` first when building any HUD/menu screen. Memory: `feedback_siegefx_ui_authenticity` and `project_siegefx_ui_gas`.

### Pcontent rarity lives in template *names*, not in an attribute
**What happened.** Wiring spec rolls (`#weapon/-rare(1)/200-314`, `#*/-unique(2)/175-286`), the obvious next step was "look up `equip_rarity` on each template and filter." The attribute doesn't exist. There's no `[gui][equip_rarity]`, no `[common][rarity]`, no enum field anywhere on the ~2,800 weapon/armor templates that ship in `Logic.dsres`. Rolling under the rarity flag was a no-op until we figured out where DS1 was actually keeping the tier.

**Why.** DS1 splits the rarity signal across two different places. Uniques are mass-flagged for the normal-rolls path via `[common] is_pcontent_allowed = false` (every `cb_un_*` and `bo_*_un_*` template carries it; the runtime excludes them from generic specs). Beyond that, rarity is encoded in the template *name segments* — `_ra_` = rare, `_un_` = unique, else normal: `cb_2h_axe_battle_ra_028` is rare, `bo_bo_le_ra_010` is rare boots, `cb_un_2h_troll_rock` is unique. That's the same convention GPG's internal `gaspy` tooling parses in `equipment.py:parse_template_name`. Without name-segment classification, a `-rare(N)` modifier has nothing to filter on and falls back to the whole bucket, which is how we ended up with rare specs returning generic items.

**Fix.** Two-step: at index time, walk each template name's segments after the type prefix and tag the entry with `Rarity = Normal | Rare | Unique`; at resolve time, the rarity-modifier branch (`-rare(N)` / `-unique(N)`) restricts candidates to the matching tier, and the normal branch additionally drops anything with `is_pcontent_allowed = false`. Two related quirks fall out of the same investigation: spec **power** has no attribute either — for weapons it's `round((attack.damage_min + attack.damage_max) / 2)`, for armor it's `round([defend][defense])` — and **armor templates don't author `[aspect][model]`** because helms, boots, and body chests are texture overlays on the body mesh (only shields ship a free-standing mesh). The indexer can't require `aspect.model` for armor or you lose 435 of the 870 entries. Diagnostic: `siegefx pcontent dump <tank>` lists every bucket with rarity tags and runs sample rolls under any spec. Memory: `project_siegefx_pcontent_resolver`.

---

## Actor / combat / progression

### `NavFollower.Position` had a private setter — save restore needed a Teleport API
**What happened.** Phase 19b first-cut tried to assign actor positions directly during save load. Compile error: `NavFollower.Position` is `{ get; private set; }`.

**Why.** The follower is the one true source for actor placement at runtime, and direct external writes would desync the path-trace state. The private setter was deliberate.

**Fix.** Added `NavFollower.Teleport(Vector3)` that sets Position, sets Target to the same point, marks ReachedGoal, and clears the path. `ActorBrain.Teleport` wraps it and forces State back to Wander, so chase/attack re-aggro naturally on the next tick instead of being stuck in a stale state.

### `PlayerProgression.RestoreFromSave` must bypass `AwardXp`
**What happened.** First save-restore round-trip doubled the player's STR/DEX/INT.

**Why.** `AwardXp` runs the level-up math and applies proportional gains. On load, the *already-grown* stats are restored to the actor first; running `AwardXp` after that would add the gains a second time.

**Fix.** Separate `RestoreFromSave(totalXp, level)` that just sets the fields, and a guard in the loader that restores stats *before* progression. Plus clear `JustLeveledUp` so a load doesn't re-fire the level-up chime for a level the player crossed mid-session.

### Brain.Teleport always returns to Wander — chase/attack re-derive
**What happened.** Considered persisting the chase target / attack facing across save load.

**Why.** Those states are reactive — the next world tick will scan for hostiles in range and re-enter Chase or Attack on its own. Persisting them risks restoring an attack on an actor whose Scid no longer exists in the loaded save.

**Fix.** Save only the Wander state. Brain.Teleport clears `_attackFacing` and `_swingCooldown` and the world picks up where it left off in one tick.

---

## Audio

### Z-axis flips on positional audio sounded "right" but were wrong
**What happened.** First Phase 18 audio mix had Z negated on listener and source positions. Sounds appeared to pan correctly until you noticed that walking *toward* an enemy made the swing sound *quieter* on the dominant side.

**Why.** OpenAL uses a right-handed coordinate system that already matches DS1's world axes. Z-flipping was carryover from an earlier renderer experiment that *did* need a flip; it was never re-evaluated when audio came online.

**Fix.** Removed the negations from both `PlayAt` and `UpdateListener`. Comment in `AudioEngine.cs` explains why so it doesn't get "fixed" back.

### Buffer-delete race in voice recycler
**What happened.** Random `AL_INVALID_OPERATION` after extended play sessions; single-source SFX that should always play would occasionally drop.

**Why.** The voice recycler was deleting the OpenAL buffer before the source had finished detaching from it. Source detach is async-ish — you have to wait for the source state to leave Playing before the buffer is safe to delete.

**Fix.** Two-stage retire: source goes back to the free pool first, buffer delete happens on the next sweep when the source is verified Stopped. Logged in the Phase 18 review commit.

### Variant-group typos are silent failures
**What happened.** A spell with a typo'd variant ID would just play nothing — no error, no warning, no fallback.

**Why.** Audio is intentionally graceful-fail (a missing SFX shouldn't crash the game). But the silence was indistinguishable from a missing file.

**Fix.** Log variant typos at load time, not at play time. The game still runs without audio; you just see the missing IDs in the console at startup.

---

## Save / load

### `System.Numerics.Vector3` doesn't round-trip through `System.Text.Json`
**What happened.** First Phase 19a serialization wrote actor positions as `{}` — empty objects. No error.

**Why.** `Vector3`'s X/Y/Z are *fields*, not properties. `System.Text.Json` serializes properties by default. Configuring it to include fields was an option, but doing so globally is invasive.

**Fix.** Local `Vec3` record struct with X/Y/Z properties, used only at the save boundary. Conversion is one line on each side. Worth the duplication to avoid leaking serializer config across the codebase.

### Atomic-write bugs hide on first write
**What happened.** `SaveStore.Save` worked perfectly in the round-trip self-test until we ran the test twice. Second call corrupted the file.

**Why.** `File.Replace` (the atomic temp+swap path) only takes the swap branch when the destination already exists. The first write hit the simple `File.Move` branch. The bug was in the swap path, exclusively.

**Fix.** Self-test always writes twice. The second write is the one that exercises the real production code path. Pattern is general — atomic-write tests must include an overwrite, not just a fresh-file case.

### Schema version mismatches must throw, not silently load
**What happened.** Considered "load best-effort" for unknown schema versions to keep old saves working through development.

**Why.** Best-effort load of an unknown schema is *worse* than a hard refusal. It produces saves that look fine until a field rolls over to a default and the player loses an item, an XP delta, or a quest flag with no trace.

**Fix.** `SaveStore.Load` throws `InvalidDataException` on schema mismatch. The self-test bumps the version on disk and asserts the throw. From v0.14.0 onward, the schema is a contract: bumping it requires a migration in `SaveStore.Load`, not silent acceptance.

### Restore must clamp — corrupt saves can't drive cooldowns negative
**What happened.** Considered trusting the saved cooldown values directly.

**Why.** A corrupt or hand-edited save with a negative cooldown would never tick back to zero (the tick guard is `if (cd > 0)` and a negative value never enters that branch — the spell is permanently locked).

**Fix.** `RestoreCooldowns` clamps to `MathF.Max(0f, value)`. Same defensive clamp pattern in `RestoreFromSave` for HP/MP. Costs nothing, prevents a class of bricked saves.

### Region check refuses cross-region splice
**What happened.** Considered loading any save into the current region.

**Why.** Save records actor `Scid` + position. If you load a save from `fh_r1` while standing in `castle_ehb_r3`, the loader would happily splice fh_r1's goblins into Ehb's halls.

**Fix.** `ApplySave` refuses (with a console message) if `save.RegionPath != _regionPath`. The frontend can offer a region-switch prompt later — the engine layer just refuses the unsafe operation.

### Inventory + equipment in one flat list, not two parallel structures
**What happened.** First save schema had `Inventory` and `Equipment` as separate fields; load logic was forking on which to use for each slot.

**Why.** The two are conceptually one list — items the player owns, some of which happen to be equipped. Splitting them into two snapshots invites them to drift out of sync (item appears equipped *and* in the bag).

**Fix.** Single `Inventory` list of slots; equipped items get an `equipped:<slot>` prefix on the slot name. Loader splits on the prefix at one site. Memory of the structure stays in the schema; runtime decomposition is trivial.

---

## .NET / interop

### Silk.NET window event model wants resize debouncing
**What happened.** Dragging the window edge to resize fired `OnResize` on every WM_SIZE — cumulatively dozens of times per drag. Each fire was attempting to reconfigure the renderer.

**Why.** Direct OS messages for resize don't coalesce; you have to do it yourself.

**Fix.** Debounce resizes with a 150ms timer; the actual reconfigure runs once after the user stops dragging. (Same pattern Emutastic uses for Vulkan swapchain resize — see `project_vulkan_resize_debounce` for the sister memory.)

### Don't `--no-verify` past hook failures
**What happened.** Tempting to skip pre-commit hooks when "I know this is fine."

**Why.** The hooks have caught real regressions multiple times — formatting-only? Sometimes. But "formatting-only" includes "dropped a `using` because formatter saw it as unused" which has shipped a build break before.

**Fix.** Always fix the hook failure. Memory: `feedback_phase_review_standing` (the broader phase-boundary protocol).

---

## Process & workflow

### One sub-slice per session — don't bundle
**What happened.** Tried to bundle Phase 17a + 17b in one push. Review found a bug in 17a that required a follow-up commit and made the diff hard to review.

**Why.** Small slices are review-able. Two sub-slices at once doubles the surface area for reviewer load and triples it for blame archaeology when something goes wrong six months later.

**Fix.** Sub-slice cadence is non-negotiable: commit, push, tag if appropriate, *then* start the next slice. Memory: `feedback_phase_review_standing`.

### Add every new phase to `test-all.bat`
**What happened.** Phase 16 added spell casting; first attempt to verify was "launch the game and try it." Discovered three minor bugs that a dedicated CLI test could have caught in seconds.

**Why.** `test-all.bat` is the project's smoke-test menu. If a phase isn't in there, the next session has to remember to test it manually. They won't.

**Fix.** Every phase ends with a new `T##` entry in `test-all.bat` — either an automated `--selftest-*` flag or a human-walkthrough script for visual phases. Memory: `feedback_siegefx_test_bat`.

### Phase boundary protocol: commit → review → fold → push → tag
**What happened.** Pushed Phase 17 before reviewing the diff. Found two issues post-push, had to push fix-up commits.

**Why.** Reviewing the diff is more honest *before* you push — pushing first creates pressure to "let it stand" rather than rework.

**Fix.** Commit locally, review the diff as if it were someone else's PR, fold any findings into the same commit (amend is fine here, it's pre-push), *then* push and tag. Memory: `feedback_phase_review_standing`.
