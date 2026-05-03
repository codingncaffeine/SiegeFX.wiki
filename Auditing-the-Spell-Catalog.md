# Auditing the Spell Catalog

## The tool we built to make recreating spells in our engine easier

Every spell in Dungeon Siege ships with a tiny "recipe" the game reads when you cast it — instructions like *"draw a lightning bolt from the caster's hand to the target, throw 16 sparks at the impact point, play this sound."* There are about 70 offensive spells, and every one has its own recipe. To bring DS1 forward we have to recreate every one of those visuals in our engine.

The natural way to do that is: cast a spell in-game, watch what happens, fix whatever looks wrong, cast again, repeat. That works for one spell. It does not scale to seventy.

Our first spell, the apprentice **zap**, took five passes and a handful of texture swaps to dial in. At that pace, finishing the rest of the catalog visually meant somewhere between fifty and a hundred more pass-throughs of "cast, look, adjust, restart." So we stopped after that one bolt and built a tool to make the rest of the work tractable instead.

## What the tool does

`siegefx spells visual-audit <Logic.dsres>` reads every spell's recipe **without running the game**. For each spell it tells us:

- Which visual ingredients the recipe asks for (a lightning bolt? a fireball? sparks? a beam?)
- Which of those ingredients our engine already knows how to draw
- Which it doesn't yet
- Which textures (the painted images that wrap around each effect) the recipe wants to use

The output is one shopping list across the whole catalog. From the live run on shipped DS1:

- **69 offensive spells**, 61 with a working effect-recipe, 8 with no cast trigger row at all
- **9 spells fully COVERED** by what the engine already draws
- **47 spells PARTIAL** — they use at least one ingredient we haven't built yet
- **5 spells UNCOVERED** — no recognized ingredient at all (more on these below)

After slices A–E shipped, the catalog visual-audit reports **16 distinct primitive `sfx create` kinds**, all OK except `sphere` (2 spells, MISS). The remaining gap moved from the primitive list to the verb list:

| Unhandled verb | Spells that hit it | Severity |
|----------------|--------------------|----------|
| `worldmsg`     | 38 | soft  |
| `get`          | 16 | soft  |
| `waitfor`      | 16 | **CRIT** — gates the impact-burst sequencing |
| `frandrange`   | 11 | soft  |
| `camerashake`  |  4 | soft  |
| `randrange`    |  2 | soft  |

`waitfor` is the only critical entry: a script that says *"wait for the projectile to collide before drawing the impact"* still runs to completion in our VM, so the impact burst lands at cast time instead of on hit. That's slice G's job. `sphere` is the last unmodeled primitive, hitting two spells.

So instead of playtesting every spell to discover the gaps one by one, we know up front exactly what to build, in priority order. The audit drove slices A–E (cylinder ground rings, sray tapered streaks, fireb directional cones, motion-handle following for orbiter / trackball / lightsource / curve, additive Glow halos, and `sfx attach`/`rat`/`offset_bone`/`direction` real dispatch) — adding each landed dozens of spells at once. The remaining work is `waitfor` collision gating (slice G, 16 spells) and `sphere` (2 spells).

## A quick example

Here's what *zap* looks like to the audit, end-to-end:

```
[COVERED  ] spell_zap                      script=zap                    create=lightning/explosion
                                           tex=b_sfx_sparkle01
```

The engine knows how to draw `lightning` and `explosion`, the script references one texture (`b_sfx_sparkle01`), nothing is unhandled. Verdict: covered. We're done.

Here's *fireball*, by contrast:

```
[PARTIAL  ] spell_fireball                 script=fireball               create=trackball/explosion/fire
                                           unhandled=if,else,worldmsg,waitfor
                                           tex=b_sfx_fireball-01,b_sfx_smoke
```

`trackball` (the rolling ball that flies through the air toward the target) is now a real renderer primitive after slice MOTION-HANDLE — it draws and the fire emitters track it correctly. Fireball still reads PARTIAL because it also uses `waitfor`, which is how the recipe says "pause here until the ball collides with something." Until that lands (slice G), the impact burst plays at cast time instead of on hit. Verdict: partial.

## The Easter egg

The audit flagged five spells as `UNCOVERED` — *no recognized visual ingredient at all*. That seemed like a bug, so we read those scripts by hand to see what was going on.

It turns out **the original Gas Powered Games team never finished those spells**. Here's the literal source code of the `iceblast` cast script, shipped on the disc and unchanged for twenty-three years:

```
[[
            // only a sound now, should hook up an effect. -ET

            sound play s_e_spell_iceblast_cast at #TARGET_POSITION dist 3 30;
            ]]
```

`-ET` is presumably a developer's initials — they ran out of time, left a TODO comment, shipped the spell with a sound effect and no visual, and the studio dissolved before anyone got back to it. The same is true for `icefury`, `iceshard`, `lightning_storm`, and `explosive_powder`: all sound-only stubs in retail DS1.

So those five spells are already over-delivering compared to what shipped in 2002 — our placeholder fallback gives them more of a visual than they ever had. Five fewer to worry about, and a small piece of game-development history surfaced in the process.

## Net effect on the work plan

The slow "cast, look, adjust, cast, look, adjust" loop that ate an evening getting one bolt right is now mostly skippable. We fix six or seven shared ingredients once, and watch dozens of spells light up correctly at the same time. That's the whole reason the tool exists: not to solve the spells problem directly, but to **convert the spells problem from a sequential grind into a few targeted build-once-fix-many tasks**.

It's the same pattern the project has used elsewhere — `region prop-textures all` did this for static-prop placements (50,680 across 81 regions, 100% textured), `region actor-coverage all` did it for NPC textures (7,517 slots, all resolve), `asp subset-fuzz` did it for mesh subsets (2,626 ASPs, zero parse failures). When you find yourself about to do something tedious 70 times, write the headless audit first.

## Running it yourself

```
siegefx spells visual-audit "D:\GOG Games\Dungeon Siege\Resources\Logic.dsres"
siegefx spells visual-audit "...\Logic.dsres" --verbose
siegefx spells visual-audit "...\Logic.dsres" --filter=fire
siegefx spells visual-audit "...\Logic.dsres" --only-uncovered
```

`test-all.bat` option **88** runs it headless and prints the receipt.
