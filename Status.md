# Status

**Current tag:** `v0.14.0` (2026-04-24)

**Playable.** Farmboy spawns in `fh_r1`, click-to-move and click-to-attack route through the live nav mesh, equipped weapons render on the hand bone, the HUD draws DS1 bitmap-font text, HP/MP bars derive from STR/DEX/INT, the inventory toggle (`I`) opens an 8×5 grid, `Esc` opens a pause menu, `Q`/`W` cast the slotted spells, audio plays positionally, and `F5`/`F9` quicksave/quickload restore the world to its prior state.

## What works at v0.14.0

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
| Spells | Two-slot hotbar, mana drain, cooldowns, projectile + heal |
| XP / leveling | Per-damage XP + kill bonus, auto-grow STR/DEX/INT |
| Audio | OpenAL Soft 3D positional — cast/swing/hit/death/level-up cues |
| Save / load | F5/F9 quicksave; JSON schema, atomic write, schema versioned |

## What's queued

- **Phase 20 — NPCs / dialogue / quests → v0.15.0.** See [Phase 20 and v1.0 Polish Plan](Phase-20-and-v1.0-Polish-Plan).
- **Phase 21 — Content integration + polish → v1.0.** Same page.

## What's deferred past v1.0

Multiplayer, the *Legends of Aranna* expansion, mod loader, launcher integration. Out of scope until v1.0 ships.
