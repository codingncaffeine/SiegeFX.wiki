# Architecture

## Solution layout

```
src/
  SiegeFX.Core       class library — file formats, gameplay rules, the parity audits; no UI
  SiegeFX.Audio      OpenAL Soft audio engine and streaming music
  SiegeFX.Runtime    game / engine host (Silk.NET window + GL + input + loop)
  SiegeFX.Tools      unified `siegefx` CLI: format tools and the headless audits
  SiegeFX.Net.Eos    Epic Online Services multiplayer (needs Epic's SDK; not in the solution)
  SiegeSmith         modding studio and world builder (WPF, Windows)
tests/SiegeFX.Tests  data-free unit tests
```

`Core` has zero rendering or platform dependencies and is intentionally MIT-clean. Everything else can import it; nothing in `Core` imports back.

## Subsystem map

| Subsystem | Lives in | Notes |
|---|---|---|
| Tank reader (`.dsres` / `.dsmap`) | `Core/Assets/Tank` | zlib decompress, LZO deferred (rare in DS1) |
| Texture pipeline (`.raw` → bitmap) | `Core/Assets/RawImage`, `Core/IO/Png` | Hand-rolled minimal PNG encoder; `.raw` is bottom-up |
| GAS parser | `Core/Gas` | Tolerates `[[ effect_script ]]` blocks as opaque |
| Skrit VM | `Core/Skrit` | Lex → parse → bind → compile → state-machine runtime |
| Static meshes (`.sno`, `.asp`) | `Core/Assets/Sno`, `Core/Assets/Asp` | SNO walkable-face flags drive nav |
| Skeletal animation (`.prs`) | `Core/Assets/Prs` | Bone skin weights, CPU pose then GPU skin |
| World streaming | `Core/World` | Door-graph BFS, cross-region stitching |
| Actor / brain / combat | `Core/Actors` | Wander/Chase/Attack states, melee + spell, XP awards |
| Pathfinding + nav | `Core/Nav` | A* on SNO walkable mesh; `NavFollower` is the position oracle |
| Spells | `Core/Actors/PlayerSpellbook`, `Core/Assets/SpellTemplate`, `Core/Assets/SpellCatalog` | Two-slot hotbar + 10 placed; mana/cooldown; cast effects compile through `SfxScriptStore` → `SfxRuntime` → particle sink |
| Save / load | `Core/Save` | JSON via `System.Text.Json`, atomic temp+replace, schema versioned |
| Renderer | `Runtime/Render` | Silk.NET 2.23 OpenGL, VAO/VBO, custom shaders |
| HUD / UI | `Runtime/Render` (`TextRenderer`, `BarRenderer`, `InventoryPanel`, `MenuButton`) | Bitmap-font glyph atlas, screen-down ortho |
| Audio | `SiegeFX.Audio` (`AudioEngine`, `MusicPlayer`, `WavLoader`) | OpenAL Soft via Silk.NET, 3D positional, graceful-fail; a system OpenAL wins on Linux, the bundled one is the fallback |
| SFX VM (sfx_script) | `Core/Sfx/SfxScriptStore`, `Core/Sfx/SfxRuntime` | Compiles DS1 `[effect_script*]` blocks to an IR and ticks them headlessly; same VM drives the live renderer and the `siegefx sfx run` audit |
| Parity audits | `Core/Parity` (`CommandCatalog`, `EngineVocabulary`), `Tools/ParityLedger` | The dispatcher and the audit share one command catalog; the ledger reads the names compiled into the engine — see [Parity](Parity) |
| Particle backend | `Runtime/Render/ParticleSystem` (impl of `Core/Sfx/IParticleSink`) | GL-billboard system; primitives: Fire / Smoke / Steam / Spark / Lightning / Projectile / Cylinder / Sray / Fireb / Glow halo |

## Cross-cutting design choices

**No platform-specific code in `Core`.** SiegeSmith (WPF) and the Runtime (Silk.NET window) own their own platform glue. `Core` runs anywhere .NET 10 runs; the engine builds for Windows and Linux, and only its Windows build carries the video recorder.

**One source of truth for actor position.** `NavFollower.Position` is private-set; external mutation goes through `Teleport`. Save load uses this. Avoids desync with the path-trace state.

**Floats stored, ints displayed.** STR/DEX/INT auto-grow in fractional ratios per `formulas.gas`. Display layer rounds; storage layer never does. Over many levels, the fractional drift is what makes a Melee build actually scale.

**Multiclass is universal.** Every PC has all four skills + a single XP pool. The "class" in the manual is a starting kit, not a runtime role lock.

**Audio is graceful-fail.** Missing device or missing sample logs and continues. Never crashes the game.

**Save schema is a public contract.** From `v0.14.0` onward, bumping `CurrentSchemaVersion` requires a migration path in `SaveStore.Load`, not silent acceptance.

## SNO geometry: render vs. nav are parallel, not unified

A DS1 SNO file ships **two parallel representations of its geometry**, and a lot of behavior depends on knowing which one you're touching.

**Render side** (`SnoModel.Corners[]` + `SnoModel.Surfaces[]`)
- One flat `Corner` pool per SNO — position, normal, RGBA, UV.
- `Surface[]` is keyed by **texture/material**. Each surface carries a triangle-index range into the corner pool plus the texture name.
- There is no per-logical-region grouping in the render structures. A single mesh draw walks all surfaces; the only natural unit of culling is the whole SNO.

**Nav side** (`SnoModel.LogicalGroupings[]`, a.k.a. "lnodes")
- Separate `NavFace[]` arrays carrying full A/B/C vertices (not indices into the render corner pool — the nav simplifier produces different topology than the render mesh).
- Each grouping has a `FloorKind` (Floor / Water / Ignored), a coarse AABB, and (in shipped DS1 SNOs) its own BSP tree.
- Logical groupings are NAV-ONLY. They do not drive rendering.

**Consequences.**
1. `fade_nodes(snode_guid, lnode_a, lnode_b, ..., mode)` from `special.gas` targets logical groupings, but DS1's renderer cannot natively hide *part* of an SNO's render geometry — there's no triangle→lnode reverse map in the on-disk format. The way it works in practice is that "fade the upper structure of the farmhouse" enumerates ALL the snode's lnodes (e.g. lnodes 1..5) and the runtime effectively hides the whole snode. The basement is a different snode entirely.
2. SiegeFX implements this the same way: **render fade is whole-snode-granular, nav fade is lnode-granular.** The render gate consults `_fadedSnodeCounts` (any-lnode-hidden ⇒ skip the whole snode); the nav gate consults `NavMesh.FadeHidden[]` which is per-triangle via `SourceSnodeGuid` + `SourceLnodeIndex`.
3. Partial-snode-fade cases (gas lines that list only some lnodes of a snode plus some of another) exist but are rare in shipped DS1 data — they appear on small architectural pieces where each snode has only one or two lnodes, so "fade one lnode" and "fade the snode" produce the same result. If a partial-fade case ever needs true per-lnode rendering, the load-time work is: build a per-triangle lnode map from the corner-pool positions back into `LogicalGrouping.Faces` via spatial lookup, then either split the mesh into per-lnode submeshes or pipe per-vertex lnode index into the shader.

## Where to start reading

1. `Runtime/Render/RenderHost.cs` — owns the window, GL context, input, main loop. The orchestrator.
2. `Core/Actors/Actor.cs` + `ActorBrain.cs` — what an actor is and how it decides what to do.
3. `Core/Nav/NavFollower.cs` — how an actor moves.
4. `Core/Gas/*` — the data layer everything feeds off of.
5. `test-all.bat` — every shipped phase has a verification entry; reading the menu top-to-bottom is the fastest tour of what works.
