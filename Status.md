# Status

**Current tag:** `v0.15.0` (NPCs / dialogue / quests / vendors). Phase 21 polish in progress; SC-SPELL-VISUAL slices A–E shipped 2026-04-29 → 2026-05-02.

**Playable across the world.** Farmboy spawns in `fh_r1`, click-to-move and click-to-attack route through the live nav mesh, equipped weapons render on the hand bone, the HUD draws DS1 bitmap-font text, HP/MP bars derive from STR/DEX/INT, the inventory toggle (`I`) opens an 8×5 grid, `Esc` opens a pause menu, `Q`/`W` cast the slotted spells with per-element tinting (fireball orange, iceshard cyan, zap blue) plus 3D positional audio, and `F5`/`F9` quicksave/quickload restore the world losslessly. RMB on a `say`-tree NPC opens a branching dialogue panel; quests journal and persist across saves; vendors stock and trade for gold dropped by enemies.

## What works at v0.15.0

| Subsystem | State |
|---|---|
| Tank reader (`.dsres` / `.dsmap`) | List + extract |
| Texture pipeline (`.raw` → bitmap) | Working |
| GAS parser | Hierarchical templates + configs |
| Static meshes (`.sno` terrain, `.asp` mesh) | On screen |
| World streaming | Walk across connected SNO nodes |
| Skeletal animation (`.prs` keyframes) | Working |
| Skrit VM | Interprets shipped `.skrit` |
| Actor system + GAS spawn | 181 actors per region (krug/phrak/gremal/chicken/skrubb — 17 archetypes) |
| Pathfinding + nav | A* on SNO walkable surfaces |
| Combat + stats | HP/MP/armor from templates; melee + spell damage; loot drops |
| Player character + input | RMB target / LMB move; camera follow |
| Inventory + items | Grid inventory, equip slots, pickup |
| UI / HUD | Bitmap font, HP/MP bars, inventory, pause menu |
| Spells | Two-slot hotbar, mana drain, cooldowns, projectile + heal; sfx_script VM renders 14 of 16 catalog primitive kinds (cylinder/sray/fireb/orbiter/trackball/lightsource/curve/glow halos plus core fire/smoke/lightning/explosion/sparkles/flurry); see [Auditing the Spell Catalog](Auditing-the-Spell-Catalog) |
| XP / leveling | Per-damage XP + kill bonus, auto-grow STR/DEX/INT |
| Audio | OpenAL Soft 3D positional — cast/swing/hit/death/level-up cues |
| Save / load | F5/F9 quicksave; JSON schema, atomic write, schema versioned |

## What's queued

- **Phase 21 — Content integration + polish → v1.0.** SC-SPELL-VISUAL slices A–E landed; remaining spell-VFX work is per-bone resolution (slice F), `waitfor` + collision gating (slice G — gates 16 PARTIAL spells' impact bursts), and per-script texture honoring (slice H). See [Phase 20 and v1.0 Polish Plan](Phase-20-and-v1.0-Polish-Plan).

## What's deferred past v1.0

Multiplayer, the *Legends of Aranna* expansion, mod loader, launcher integration. Out of scope until v1.0 ships.
