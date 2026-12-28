# AZS configuration

AZS has one SERVER config file. On a 1.20.1 Forge client the per-world file is

```
run\saves\<world>\serverconfig\azs-server.toml
```

and on a dedicated server it is

```
<server folder>\world\serverconfig\azs-server.toml
```

(Forge's config table: SERVER configs live in `<world>/serverconfig`; the GameTest server log shows the
same path as `Configuration file .\world\serverconfig\azs-server.toml is not correct. Correcting`.) The
file is created the first time the world loads. **Stop the server before editing it**: Forge reads the
SERVER config when the world loads, and an edit to a running server is not picked up by AZS.

To give new worlds a starting template, put a copy in Forge's `defaultconfigs\` folder; Forge copies the
default configs when it creates a world. The template is optional — without it the defaults below are used.

Forge validates range values while reading the file. An out-of-range value is **reset to the default** (it is
not clamped to the nearest bound) and Forge logs the correction; this is the 1.20.1 behaviour.
AZS then checks the rules between keys on the effective
values, so AZS still sees a valid snapshot. Existing worlds keep their saved value; Forge does not overwrite
a valid value when a default changes. To adopt a new default, set the value explicitly or remove that key
while the world is stopped. This matters for `breaking.enabled`: a world created while the default was
`false` keeps its saved `false` after the default changes to `true`.

## Options

There are 110 options. The table is generated from the `ConfigRules` option list, so the keys, order,
defaults and bounds below are the ones the mod actually loads; the `profile` values are the `Profile`
enum constants. The rules *between* keys (`perf.midRange`, `horde.maxRadius`, the blood-moon chance sum)
are described in the sections after the table.

| Key | Default | Range | Comment |
| --- | --- | --- | --- |
| `breaking.enabled` | `true` | boolean | Master switch for block breaking. |
| `breaking.drops` | `true` | boolean | Drop vanilla loot when a block is broken without a tool. |
| `breaking.hardnessCap` | `5.0` | `0.0` – `50.0` | Backstop hardness; the block allowlist is still required. |
| `breaking.ticksPerHardness` | `80` | `1` – `1200` | Break duration = block hardness x this value. |
| `breaking.minTicks` | `40` | `1` – `6000` | Lower clamp of the break duration. |
| `breaking.maxTicks` | `600` | `1` – `12000` | Upper clamp of the break duration. |
| `breaking.maxActivePerDimension` | `16` | `0` – `256` | Maximum simultaneous breakers per dimension; 0 means no zombie may start breaking. |
| `breaking.digDown` | `true` | boolean | Allow a tagged zombie to dig a staircase down to a player below. |
| `breaking.maxDigDepth` | `16` | `1` – `64` | Maximum stair steps in one dig attempt. |
| `breaking.digHorizontalRange` | `12` | `4` – `24` | Widest horizontal distance at which a zombie may start a staircase down to a player below; a running attempt keeps its 4-block checks, and 4 is the old rule. |
| `breaking.digTeamSize` | `4` | `0` – `16` | Most zombies that may dig for one player at once; 0 means no limit. A zombie without a place does not search for a dig step. |
| `breaking.digResume` | `true` | boolean | When a dig attempt ends on breaking.maxDigDepth and the target is still below, start a fresh attempt from where the zombie stands once breaking.digResumeCooldownTicks have passed; off keeps the attempt a dead end. |
| `breaking.digResumeCooldownTicks` | `40` | `0` – `400` | Ticks a zombie waits before the next dig attempt after a depth cap, a NO_SLOT or a busy shaft cell. |
| `breaking.breakUp` | `true` | boolean | Let a zombie break the solid block over its head (feet+2) when its target is at least 2 above and it is within building.maxPillarReach, then keep climbing to it. |
| `protection.enabled` | `true` | boolean | Respect mobGriefing, spawn protection, protection events and protection.neverBreak for every AZS break, blast and placement. |
| `protection.neverBreak` | `[]` | list of block ids or `#tags` | Block ids or #tags AZS must never break or replace. |
| `tools.enabled` | `true` | boolean | Master switch for zombie hand tools. |
| `tools.chance` | `0.25` | `0.0` – `1.0` | Chance a tool-user zombie is given a tool on spawn. |
| `tools.ironFromDay` | `3` | `0` – `1000` | First day iron tools appear. |
| `tools.diamondFromDay` | `7` | `0` – `1000` | First day diamond tools appear. |
| `tools.diamondBreaksObsidian` | `true` | boolean | Allow a diamond+ pickaxe to break obsidian slowly. |
| `tools.maxHardTicks` | `1200` | `20` – `6000` | Upper clamp for the diamond-on-hard-block break duration. |
| `sappers.enabled` | `true` | boolean | Master switch for TNT sappers. |
| `sappers.chance` | `0.05` | `0.0` – `1.0` | Chance a sapper-tagged zombie is given a TNT head on spawn. |
| `sappers.fuseTicks` | `40` | `10` – `200` | Fuse ticks before a sapper detonates its own blast. |
| `sappers.radius` | `3` | `1` – `5` | Blast radius in blocks. |
| `sappers.maxBlocks` | `40` | `1` – `125` | Maximum blocks broken by one blast. |
| `sappers.maxResistance` | `6.0` | `0.0` – `1200.0` | Blast-resistance cap; harder blocks (obsidian at 1200) never break. |
| `sappers.triggerRange` | `2` | `1` – `4` | How close the blocking cell must be to arm a fuse. |
| `sappers.maxFusesPerDimension` | `4` | `1` – `64` | Maximum simultaneous fuses per dimension. |
| `building.enabled` | `true` | boolean | Master switch for pillar building. |
| `building.maxHeight` | `0` | `0` – `384` | Maximum cobblestone placed in one pillar attempt; 0 = no AZS cap, so a pillar builds until it is level with its target or the world's build height. |
| `building.maxPillarReach` | `16` | `1` – `32` | How far horizontally (blocks) a zombie may stand from its target and still start a pillar. |
| `building.stepOut` | `true` | boolean | When a pillar is refused only because another entity occupies its start cell, walk to the nearest free standing cell within 3 blocks and build from there. |
| `building.maxBridgeLength` | `16` | `1` – `32` | Maximum cobblestone placed in one bridge attempt. |
| `building.bridgeOverFluids` | `true` | boolean | Allow bridge blocks to replace water or lava in the next floor cell. |
| `building.bridgeAfterPillar` | `true` | boolean | Start the bridge on the tick a pillar becomes level with its target instead of waiting for the stall, probe and cooldown chain. |
| `building.maxBlocksPerTargetPerMinute` | `0` | `0` – `64` | Rolling per-target building limit; 0 = no limit (default). |
| `building.maxActivePerDimension` | `40` | `0` – `256` | Maximum simultaneous pillar builders per dimension that still hold a slot; 0 disables building. |
| `building.slotReleaseBlocks` | `15` | `0` – `256` | Blocks an attempt may place before it releases its building slot and keeps building; 0 never releases (old behaviour). |
| `building.maxTotalPerDimension` | `120` | `0` – `512` | Hard cap on builders still building per dimension, released slots included. |
| `building.retargetCooldownTicks` | `20` | `0` – `600` | Cooldown after a build attempt ends because the target moved, instead of ai.giveUpCooldownTicks. |
| `ai.thinkIntervalTicks` | `10` | `1` – `100` | Ticks between AI decisions. |
| `ai.stuckTicks` | `20` | `20` – `1200` | Ticks without progress before the zombie is considered stuck. |
| `ai.repathCooldownTicks` | `40` | `20` – `1200` | Minimum ticks between path recalculations. |
| `ai.giveUpCooldownTicks` | `600` | `0` – `72000` | Ticks to give up on an unreachable target. |
| `ai.maxBlocksPerTargetPerMinute` | `0` | `0` – `64` | Rate limit for blocks broken per target per minute; 0 = no limit (default). |
| `ai.targetMemoryTicks` | `1200` | `0` – `6000` | Ticks a zombie keeps hunting a player it lost sight of; 0 = vanilla behaviour. |
| `ai.surroundEnabled` | `true` | boolean | AZS zombies that share a target pick different free cells next to it, so they do not queue behind one another. |
| `ai.drownedKeepAbilities` | `true` | boolean | A zombie that turns into a Drowned keeps its AZS goals, horde membership and blood-moon looks; natural Drowned are never touched. |
| `ai.swimSpeedBonus` | `1.0` | `0.0` – `3.0` | Swim speed bonus for AZS zombies: 1.0 = +100 %, 0 = off. |
| `ai.chaseSpeedBonus` | `0.2` | `0.0` – `1.0` | Movement speed bonus for an AZS zombie chasing a target on land: 0.2 = +20 %, 0 = off. |
| `lava.graceTicks` | `200` | `0` – `1200` | Ticks an AZS zombie ignores fire and lava damage from its first entry. A refused hit shows no red flash, plays no hurt sound and takes no knockback. The grace runs once: a short step out of fire and lava does not start a new one, and the count resets only after the zombie stays out of both for this long. 0 = off. |
| `hunting.enabled` | `true` | boolean | Master switch for sense and pack hunting. |
| `hunting.senseRange` | `24` | `0` – `64` | Hidden-player sensing range; 0 means line of sight only. |
| `hunting.followRange` | `64` | `16` – `128` | FOLLOW_RANGE applied to hunting zombies on join. |
| `hunting.scanIntervalTicks` | `20` | `5` – `200` | Minimum ticks between hunting scans. |
| `hunting.packAlertRange` | `16` | `0` – `48` | Pack-alert radius; 0 disables pack alerts. |
| `hunting.packAlertMax` | `4` | `0` – `16` | Maximum hunters alerted at once; 0 disables pack alerts. |
| `flowfield.enabled` | `false` | boolean | Master switch for the shared route map (one flow field per player group). |
| `flowfield.radius` | `48` | `16` – `96` | Horizontal half-size of the sampled map box around a group's centre. |
| `flowfield.verticalRange` | `16` | `4` – `32` | Vertical half-size of the sampled map box around a group's centre. |
| `flowfield.refreshTicks` | `20` | `10` – `200` | Ticks between two rebuilds of the same group's map. |
| `flowfield.nodeBudgetPerTick` | `20000` | `1000` – `200000` | Nodes one map build may process per server tick (scan cells and queue pops share it). |
| `flowfield.breakCostPerHardness` | `6` | `0` – `100` | Added move cost per hardness point of a cell the route must break. |
| `flowfield.maxFall` | `3` | `1` – `4` | Deepest straight drop the map treats as a move. |
| `flowfield.groupRadius` | `32` | `8` – `128` | Maximum distance between two players that share one map. |
| `routing.water` | `true` | boolean | Let the route map cross plain water (never lava); off keeps every fluid a wall. |
| `routing.waterCost` | `30` | `10` – `200` | Route cost of one water cell (a normal walking step is 10). |
| `routing.maxWaterRun` | `6` | `1` – `32` | Longest fully submerged straight run the route may require; longer runs stay blocked. |
| `routing.doors` | `true` | boolean | Price closed wooden doors, fence gates and wooden trapdoors as one door step instead of their hardness; they are still broken through the normal break path. |
| `routing.doorCost` | `20` | `0` – `200` | Extra route cost of one closed wooden door, on top of a normal walking step. |
| `perf.enabled` | `true` | boolean | Master switch for far-zombie throttling and goal trimming; NEAR zombies are never throttled. |
| `perf.nearRange` | `24` | `8` – `64` | Distance band (blocks) that is never throttled: every tick, exactly as before. |
| `perf.midRange` | `48` | `16` – `128` | Distance band (blocks) that thinks every perf.midInterval ticks; must be >= perf.nearRange. |
| `perf.midInterval` | `2` | `1` – `10` | Ticks between our per-zombie work for MID zombies, staggered by entity id. |
| `perf.farInterval` | `10` | `1` – `40` | Ticks between our per-zombie work for FAR zombies, staggered by entity id. |
| `perf.bandRefreshTicks` | `20` | `1` – `100` | Ticks between two nearest-player distance samples for one zombie. |
| `perf.trimGoals` | `true` | boolean | Remove vanilla goals that do nothing in a siege from obstacle breakers (only with perf.enabled). |
| `horde.enabled` | `true` | boolean | Master switch for the nightly horde; every other horde key only applies while it is on. |
| `horde.totalPerNight` | `400` | `10` – `2000` | Zombies in a full-strength night; the early nights scale this down. |
| `horde.firstNightFraction` | `0.25` | `0.05` – `1.0` | Fraction of totalPerNight on night 1; rises linearly to 1.0 on horde.fullAtNight. |
| `horde.fullAtNight` | `7` | `1` – `30` | Night on which the horde reaches its full horde.totalPerNight size. |
| `horde.maxAlive` | `200` | `1` – `500` | Maximum horde zombies alive at once per group; the rest are spawned as earlier ones die. |
| `horde.spawnPerTick` | `4` | `1` – `20` | Maximum horde zombies spawned per group per tick. |
| `horde.minRadius` | `24` | `16` – `64` | Inner radius of the spawn ring around a group player. |
| `horde.maxRadius` | `48` | `24` – `128` | Outer radius of the spawn ring; must be at least horde.minRadius + 8. |
| `horde.caveSpawn` | `true` | boolean | When a group player is at least 16 blocks below the surface at their x/z, place part of that player's spawns in a cave within 12 blocks of their y instead of on the surface; a column with no valid cave cell falls back to its surface. |
| `horde.caveSpawnFraction` | `0.5` | `0.0` – `1.0` | Fraction of the spawns for a deep player that are placed underground; the rest stay on the surface. |
| `horde.groupRadius` | `64` | `16` – `256` | Maximum distance between two players that share one horde. |
| `horde.showBossBar` | `true` | boolean | Show one boss bar per horde with the remaining count. |
| `horde.showTitle` | `true` | boolean | Show the night-start title and subtitle. |
| `bloodmoon.enabled` | `true` | boolean | Master switch for the blood moon; it needs horde.enabled as well. |
| `bloodmoon.everyNights` | `3` | `2` – `10` | Every Nth night is a blood moon; night 3 with the default. |
| `bloodmoon.hordeMultiplier` | `2.0` | `1.0` – `4.0` | That night's horde size is horde total x this value; maxAlive and spawnPerTick stay. |
| `bloodmoon.speedBonus` | `0.20` | `0.0` – `1.0` | Movement speed bonus for blood-moon zombies; 0.20 = +20 %. |
| `bloodmoon.breakMultiplier` | `1.5` | `1.0` – `3.0` | Blood-moon zombies break blocks this many times faster. |
| `bloodmoon.toolTierBonus` | `1` | `0` – `3` | Tool tiers a blood-moon zombie gains on top of the night tier, capped at diamond. |
| `bloodmoon.armorChance` | `0.5` | `0.0` – `1.0` | Chance per armor slot of a blood-moon zombie; chainmail, iron from night 6. |
| `bloodmoon.bruteChance` | `0.10` | `0.0` – `0.5` | Chance a blood-moon spawn is a Brute; bruteChance + runnerChance <= 0.8. |
| `bloodmoon.runnerChance` | `0.15` | `0.0` – `0.5` | Chance a blood-moon spawn is a Runner; bruteChance + runnerChance <= 0.8. |
| `bloodmoon.captain` | `true` | boolean | One Blood Captain per group on a blood-moon night. |
| `bloodmoon.thunder` | `false` | boolean | Thunder and rain for the whole blood-moon night, cleared at sunrise if still ours; off by default, so a blood moon is only a longer night. |
| `bloodmoon.particles` | `true` | boolean | Red dust around nearby blood-moon zombies, at most every 20 ticks. |
| `bloodmoon.looks.brute` | `true` | boolean | Brutes get a red visible name and angry-villager particles; stats and drops are unchanged. |
| `bloodmoon.looks.runner` | `true` | boolean | Runners get a yellow visible name and a cloud trail while moving; stats are unchanged. |
| `bloodmoon.looks.captain` | `true` | boolean | Captains get a gold visible name and a black-and-red banner in the offhand. |
| `bloodmoon.blockSleep` | `true` | boolean | Refuse sleep on a blood-moon night; the bed still becomes the respawn point. |
| `commands.enabled` | `true` | boolean | Master switch for the /azs test command tree; while it is false every /azs command refuses with a red message, so a change applies on the next command (no restart). |
| `profile` | `STANDARD` | `STANDARD` or `RELENTLESS` | Behaviour profile. |
| `debug.logging` | `false` | boolean | Enable per-action end lines and the periodic summary line. |
| `debug.summaryIntervalTicks` | `600` | `20` – `72000` | Ticks between debug summary lines. |

The breaking and building options are live; see [digging](#digging-down) and
[pillar building](#pillar-building).

## Protection

`protection.enabled` (default `true`) is the master switch for all four rules: `mobGriefing`, spawn
protection, a protection mod's `BlockEvent.BreakEvent` / `BlockEvent.EntityPlaceEvent` veto, and
`protection.neverBreak`. With it `false` every AZS break, blast and placement is allowed unless the block list
or the hardness cap refuses it.

Spawn protection follows the server (dedicated servers only, like vanilla): nothing inside the world spawn's
`spawn-protection` radius is broken, blasted or replaced - overworld only - and only while the server is a
dedicated one, the radius is above 0 and the server has at least one op, which is the gate
`DedicatedServer.isUnderSpawnProtection` uses. A single-player or LAN world, where
`MinecraftServer.isUnderSpawnProtection` protects nothing, is left alone, so a base built near the world spawn
can be attacked; that is the same rule players get from vanilla. `protection.neverBreak` lists block ids and
`#tags` AZS must never break or replace; it defaults to empty and wins over the allowlist.

## Far-zombie throttling

`perf.enabled` defaults to `true`; with it off the throttle returns before doing anything and every zombie
behaves exactly as it did before the throttle existed. When it is on, a zombie is put in one of three bands by the distance to
the nearest survival player it could actually care about (creative, spectator and dead players do not count,
and a zombie with nobody around is FAR):

- **NEAR** (`perf.nearRange`, default 24 blocks) - every tick does its work, exactly as before;
- **MID** (up to `perf.midRange`, default 48) - the work runs every `perf.midInterval` ticks (default 2);
- **FAR** (beyond that) - the work runs every `perf.farInterval` ticks (default 10).

"Work" is everything driven from the zombie's obstacle ticker: target capture and re-application, the
per-tick steering, the staggered think, and the break/building decisions it produces. Vanilla is untouched:
goals, navigation, pushing and attacks keep their own schedule, so a throttled zombie still walks, still
pushes and still hits. The band is re-sampled every `perf.bandRefreshTicks` ticks rather than every tick, and
the think budget is staggered by entity id so a horde does not all think on the same tick.

A zombie is never throttled, whatever its band, when any of these is true: it owns or is running a break, it
is building a pillar, it is steering a staircase dig, it has a lit sapper fuse, it was hurt in the last 100
ticks, or its current target is closer than `perf.nearRange`.

`perf.trimGoals` (default `true`) removes four vanilla goals from obstacle breakers while the feature is on:
the turtle-egg attack goal, `MoveThroughVillageGoal`, `LookAtPlayerGoal` and `RandomLookAroundGoal`. All four
are cosmetic or unreachable in a siege. `WaterAvoidingRandomStrollGoal` is kept on purpose: an idle zombie
that no longer wanders is a change every player would see, and a removed goal cannot be put back per zombie
when the setting is turned off again.

`perf.midRange` must not be smaller than `perf.nearRange`; if a config file says otherwise the loader raises
`perf.midRange` to match and logs a warning, unless the value in the file was already out of its own range
(in which case only that range warning is reported).

## Minimal settings for a siege test

With the world stopped, set at least:

```toml
[breaking]
enabled = true
```

The rest of the defaults give a 600-tick target memory, no per-target break limit (0 = no limit) and a
16-action-per-dimension cap.

## Hunting mode

`hunting.enabled` defaults to `true`. With it off, the hunting goal is attached to a tagged zombie but
`canUse` returns after one boolean read: there is no player scan, no target change and no `FOLLOW_RANGE`
modifier, so vanilla targeting is unchanged. With it on, a zombie in `azs:hunters` can sense a hidden
survival or adventure player through walls inside `hunting.senseRange`, keeps a visible target up to
`hunting.followRange` through a transient `FOLLOW_RANGE` addition applied only on join, and on acquiring a
player target alerts up to `hunting.packAlertMax` nearby hunters with no target inside
`hunting.packAlertRange`. Alerted hunters do not alert again; each source has a 100-tick pack-alert
cooldown. `senseRange = 0` means line of sight only, and `packAlertRange = 0` or `packAlertMax = 0` disables
pack alerts.

The target selector is evaluated every other server tick. The implementation therefore uses a next-scan
gate for `hunting.scanIntervalTicks` (the first scan is staggered by entity id and later scans are at least
that many ticks apart) instead of a literal `(tickCount + id) % interval` check, which could never match an
even interval for one of the two parities. The configured value remains a minimum spacing.

## Chase speed

`ai.chaseSpeedBonus` (default `0.2`, +20 %, range 0.0–1.0) is movement speed for an AZS zombie that is chasing
its target on land. It is one `MOVEMENT_SPEED` modifier with a fixed id per zombie, `MULTIPLY_BASE`, so the value
is a share of the zombie's own base speed and a zombie never carries two of them. The value itself is the
switch: `0.0` is exactly vanilla speed.

The states that count as chasing are `FOLLOWING`, `STUCK_CHECK`, `PATH_PROBE` (the repath probe), `VERIFY_ROUTE`,
and `OBSTACLE_CHECK` and `BREAKING`, which is where the dig-down staircase plans and takes its steps. The bonus
is removed on the first tick the zombie has no target, enters water, or is in `IDLE`, `BUILDING` or `COOLDOWN`;
building a pillar already beats the player and is left as it was. Water is `ai.swimSpeedBonus`'s business, and
the two never stack. A plain vanilla zombie, a natural Drowned and anything without the AZS obstacle goal never
gets the modifier. Break and dig timings are not changed: `breaking.*` and `profile` still own those.

## Pillar building

`building.enabled` defaults to `true`. When it is on, a zombie must be in both `azs:obstacle_breakers`
(for the adaptive goal) and `azs:builders` (for permission to build). After a failed path probe, a target at
least 2 blocks above the zombie, within `building.maxPillarReach` blocks horizontally (16 by default; 3 is
the value that reproduces the pre-063 behaviour exactly), and with no open route causes `BUILDING`: the
zombie jumps and places cobblestone under itself until it lands level with the target, then bridges the
rest while `building.bridgeAfterPillar` is on.

`building.maxHeight` caps one pillar attempt: `0` (the default) means no AZS cap, so the attempt places
until the zombie is level with its target or the level's build height (`level.getMaxBuildHeight()`) stops it,
whichever comes first; `1`–`384` cap the attempt at that many blocks, as before.
`building.maxBridgeLength` caps one bridge attempt.
`building.stepOut` (default `true`) covers the crowd case: when the only thing refusing a pillar is another
entity in its start cell, the zombie looks for the nearest free standing cell within 3 blocks (a 7×7×3 band:
solid floor, two free cells above, no entity, loaded, within one block of its own Y, reachable by
navigation), reserves it so two zombies never take the same cell, walks there for up to 40 ticks and starts
the pillar from there. No cell found, or not reached in time, refuses the attempt as before.
`building.bridgeAfterPillar` (default `true`) starts the bridge on the tick a pillar lands level with a target
that is within `building.maxBridgeLength` horizontally and at most one block up or down, without releasing
the active slot and without the stall, probe and cooldown chain; with it `false` the old chain runs.
`breaking.breakUp` (default `true`) is the other half of a climb: when the target is at least 2 blocks
above, the zombie is within `building.maxPillarReach` horizontally, and the block two blocks over its feet
(`feet+2`, the cell a pillar has to climb into, and the plank floor of a player standing right above) is
solid and eligible, the zombie breaks that one block through the normal break path - `blockProtection`
(mobGriefing, spawn protection, claims, `protection.neverBreak`), the allowlist, hardness timing, tools and
the coordinator's one-action-per-zombie rule - and then keeps climbing. With it `false`, or when the block
is refused, the attempt is the pre-063 one. An attempt that has placed nothing for 40 ticks first walks out
once to a free cell (the `building.stepOut` path above) before it gives up.
`building.maxBlocksPerTargetPerMinute` is a rolling 1200-tick cap on
placements for the current target; 0 means no limit (the default), while 1–64 cap the window.
`building.maxActivePerDimension` caps the builders in one dimension that still hold a slot; 0 disables
building. Once an attempt has placed `building.slotReleaseBlocks` blocks (15 by default, 0 = never) it gives
its slot back and keeps building, so a few long climbers no longer starve the zombies behind them;
`building.maxTotalPerDimension` (120 by default) is the hard cap on everyone still building, released slots
included, and abort, death, unload and chunk-unload free both counts. The feature is still inert while
`building.enabled = false`. Breaking does not have to be enabled for building
to run. A bridge also requires `building.bridgeOverFluids = true` to replace water or lava; with it false
the zombie refuses the cell and never enters the fluid.

Each placement checks that the cell is replaceable, has no other entity box, that the cell two
blocks above has room, that the surrounding 3×3×3 area is loaded, and that `mobGriefing` and the Forge
`BlockEvent.EntityPlaceEvent` both allow it. Pillar cells must also be non-fluid; bridge cells may hold
water or lava when `building.bridgeOverFluids` is true. An attempt that ends because of the target - it moved,
its level changed, a new target was chosen, or a per-attempt length cap was reached - reports
`BUILD_RETARGET`, waits `building.retargetCooldownTicks` (20 by default) and re-runs the obstacle check;
every real failure keeps the normal `ai.giveUpCooldownTicks` wait. A
target at the same level after a grounded landing ends a pillar with `BUILD_REACHED`; a bridge ends when
the next floor is solid, the route opens, melee reach is visible, or the length/refusal/60-tick timeout
stops it. A target change, removal or feature disable aborts either attempt.

## Digging down

`breaking.digDown` defaults to `true` (it defaulted to `false` before Task 67). With `breaking.enabled` also on, a zombie in
`azs:obstacle_breakers` whose target's feet are at least 2 blocks below, no more than 4 blocks away
horizontally, and whose path probe found no route digs a staircase instead of a straight shaft. One step
clears the three cells in front of the zombie (head, feet and floor level), then the zombie steps forward
and down one block; the cell under the new feet is never cleared and must stay solid and hazard-free. A
missing support (drop) or a Task 30 hazard under it refuses the step with `DIG_UNSAFE`. The direction is
the dominant axis toward the target, frozen for the whole attempt; a target nearly straight below uses the
zombie's facing. Every cell is broken through the normal `ServerBreakCoordinator`, so the allowlist,
hardness cap, `mobGriefing` and both destroy events still apply; obsidian or another refusal ends the
attempt with the normal cooldown. `breaking.maxDigDepth` (1–64, default 16) caps the steps in one attempt.
`breaking.digHorizontalRange` (4–24, default 12) decides how far sideways a dig may **start**; 4 is the old
rule, and a running attempt keeps its own 4-block checks. `breaking.digTeamSize` (0–16, default 4) is the
most zombies that may dig for one player at once; 0 means no limit, the old behaviour. A zombie without a
place does not search for a dig step, and the place comes back when its digger dies, unloads, changes
target or gives up. A staircase also never steps past the player's column or below the player's feet: the
attempt ends and the next one recomputes its heading, so a turn happens between attempts only.
With `breaking.digResume` on (the default), an attempt that ends on that cap while the target is still at
least two blocks lower is not a dead end: the zombie starts a fresh attempt from where it stands after
`breaking.digResumeCooldownTicks` (0–400, default 40). The cap stays per attempt, so a chained dig reaches any
depth; a shaft cell that is busy or has no free break slot is retried after the same cooldown instead of
ending the chase.
Normal following and breaking resume as soon as the target is less than 2 blocks below.

A sealed room whose air starts only one or two blocks away is handled by a final entry drop: when an
adjacent room-air cell is one to three blocks below and has a solid room floor under it, the zombie clears
the solid column above that cell (still top to bottom and still through the `ServerBreakCoordinator`) and
drops in. The drop is never more than three blocks, the room floor is never cleared, and a hazard anywhere
in the column refuses it as `DIG_UNSAFE`; the normal one-block staircase remains the path everywhere else.

## Shared route map

`flowfield.enabled` defaults to `false`; with it off the manager returns before allocating anything and every
zombie behaves exactly as after Task 44. When it is on, each dimension groups its survival/adventure players
(single-link, `flowfield.groupRadius`), and each group gets ONE distance map: a box of `flowfield.radius`
horizontally and `flowfield.verticalRange` vertically around the group's centre. Every standing spot in that box
is labelled with the cost of reaching the group through it: a walking move costs 10, and every breakable cell a
move must clear adds `10 + ceil(hardness × flowfield.breakCostPerHardness)` (dirt 0.5 → 13, stone 1.5 → 19,
cobblestone 2.0 → 22), so dirt is preferred over stone over cobblestone. Unbreakable cells are walls; lava and
unloaded chunks are walls too, and so is plain water unless `routing.water` is on (below).

The map is sampled and solved in time slices (`flowfield.nodeBudgetPerTick`), is rebuilt every
`flowfield.refreshTicks`, and doubles buffers: zombies keep using the last finished map while the next one is
built. Sampling never loads a chunk and classifies a block exactly as the break path would for a bare-handed
zombie (`Eligibility.check` with `breaking.hardnessCap`).

`routing.water` (default `true`) lets a move enter still plain water at `routing.waterCost` (a walking step
is 10), as long as the fully submerged straight run it commits to is no longer than `routing.maxWaterRun`;
lava, flowing water and any fluid while the switch is off stay walls. `routing.doors` (default `true`) prices
a closed wooden door, fence gate or wooden trapdoor as one step plus `routing.doorCost` instead of its
hardness, so the map prefers opening one over digging round it; the door itself is still broken through the
normal `ServerBreakCoordinator`, only a closed *wooden* door qualifies, and iron doors stay refused. Both
switches are on by default, and both only matter while `flowfield.enabled` is on: with them off nothing about
the map changes.

Hunters (`azs:hunters`) and obstacle breakers
(`azs:obstacle_breakers`) follow the map every `ai.repathCooldownTicks`: they walk up to 8 spots ahead when the
route is walkable, and when the very next move needs a break the cell goes through the normal
`ServerBreakCoordinator` request, so the allowlist, hardness cap, `mobGriefing`, protection mods, tools and
sappers all still apply. While the map owns a walking route and the zombie is keeping up with it, the Task 44
stuck-break command is held back so walking round a wall does not knock a hole in it; two consults without a
block of progress hand routing back to the old behaviour. Anything the map does not know (target outside the
box, no route, feature off) leaves today's stuck → brain → build/dig logic untouched.

With `debug.logging = true` a finished build logs one line per group
(`[AZS] flow build group=1 spots=11640 ticks=32 nodes=318948`) and a zombie using the map logs one line per
consult (`[AZS] flow step id=61 next=207,-60,-200 break=none`). Both are off in normal play.

## Reading the debug brain lines

`ai.maxBlocksPerTargetPerMinute` is a rolling-window limit, not a lifetime budget: when positive, at most
this many **completed** breaks per target are allowed in the last 1200 ticks (one minute). The default 0
means no limit, and the zombie never enters the rate-limit cooldown. A break that is refused, cancelled or
vetoed by a protection mod does not consume a slot. When a positive limit is reached, the zombie stops
asking for breaks and waits out `ai.giveUpCooldownTicks` before it follows and probes again; with the
default 600 ticks that is 30 seconds (the RELENTLESS profile halves the wait). It keeps the target: the
cooldown is a pause, not a loss of memory.

With `debug.logging = true`, every change of a zombie's brain state writes exactly one line:

    [AZS] brain id=123 FOLLOWING->STUCK_CHECK reason=STALLED target=Steve pos=10,64,-3

`reason` is the "why not": `RATE_LIMITED` means the per-minute limit suppressed the break attempt,
`REFUSED` means the block itself is not eligible, `BUSY` means another zombie already owns that position,
`CANCELLED`/`COMPLETED` describe how a running break ended, `EMPTY_LIMIT` means six checks in a row found
both probed cells open, `MEMORY_EXPIRED` means the remembered player passed `ai.targetMemoryTicks`,
`TARGET_LOST` means the player died, logged out, changed dimension or became creative/spectator, and
`COOLDOWN_OVER` means the wait ended. `BUILD_STARTED`, `BUILD_REACHED` and `BUILD_REFUSED` describe the
pillar-building entry, grounded arrival and refusal/timeout. The state names on either side of `->` are the
ones in `BrainState`.
Lines appear only on a change, never per tick; `target=none` means there was no valid player at that tick.
Use these lines together with the per-action `[AZS] break ...` lines: the brain line says why an attempt did
not start, and the break line says what happened after it did.

## The nightly horde

`horde.enabled` defaults to `true`; with it off the manager reads one boolean per tick and returns, and no
other `horde.*` key has any effect. When it is on, the overworld gets one horde per group of survival players
(players within `horde.groupRadius` of each other share a horde):

| key | default | range | meaning |
|---|---|---|---|
| `horde.enabled` | true | on/off | master switch |
| `horde.totalPerNight` | 400 | 10 ~ 2000 | zombies in a full-strength night |
| `horde.firstNightFraction` | 0.25 | 0.05 ~ 1.0 | share of that total on night 1 |
| `horde.fullAtNight` | 7 | 1 ~ 30 | night on which the total is reached |
| `horde.maxAlive` | 200 | 1 ~ 500 | live cap per horde; the rest is a count |
| `horde.spawnPerTick` | 4 | 1 ~ 20 | refill rate per horde per tick |
| `horde.minRadius` | 24 | 16 ~ 64 | inner spawn-ring radius |
| `horde.maxRadius` | 48 | 24 ~ 128 | outer spawn-ring radius, at least `horde.minRadius + 8` |
| `horde.caveSpawn` | true | on/off | reach a player who is deep underground |
| `horde.caveSpawnFraction` | 0.5 | 0 ~ 1 | share of a deep player's spawns placed underground |
| `horde.groupRadius` | 64 | 16 ~ 256 | players closer than this share one horde |
| `horde.showBossBar` | true | on/off | one boss bar per horde |
| `horde.showTitle` | true | on/off | the night-start title and subtitle |

Night 1 sends `horde.totalPerNight × horde.firstNightFraction` zombies, rising linearly to the full total on
night `horde.fullAtNight` and staying there. A night starts when the overworld day time crosses 13000 and ends
at 23000, detected even when `/time set` or sleeping jumps over the boundary. At most `horde.maxAlive` of a
horde are alive at once; the remaining count is spawned back at up to `horde.spawnPerTick` per tick as zombies
die, so a big night is a long fight rather than a single lag spike. Spawns land 24-48 blocks from a random
group player (`horde.minRadius`/`horde.maxRadius`) in a loaded chunk, on solid full ground with air at feet and
head, and never inside a walled base. When the group player is at least 16 blocks below the surface at their
x/z, `horde.caveSpawnFraction` of their spawns scan y within 12 blocks of that player for the same kind of
standing cell and land there; a column with no such cell falls back to its own surface, so the count never
changes. At sunrise every horde zombie is removed without drops or death; blocks
they broke stay broken. Groups are rebuilt every 100 ticks: a merge adds the remaining counts, a split shares
the remaining count in proportion to player counts, and a group whose players all left drops its unspawned
remainder while its live zombies stay until sunrise. The night counter and every remaining count are saved in
the overworld `azs_horde` data, so a restart mid-night resumes it.

### Choosing `horde.maxAlive`

The cost of a night grows with the number of horde zombies alive: about 0.025 ms of tick time per zombie
(SPEC-106). `horde.maxAlive` is the most horde zombies alive at once per group, and the default stays at 200.
Change it to fit the host:

| server | `horde.maxAlive` |
|---|---|
| small or shared host (2 cores, 2 to 4 GB) | 80 to 120 |
| normal (4 cores, 4 to 8 GB) | 200, the default |
| strong dedicated host (8 GB or more) | 300 to 500 |

This is a rough guide, not a measurement of your own server. A merged group can reach about three times the
cap, because merging groups keeps the live zombies above the per-group cap. Change the value from chat, without
a restart:

```
/azs set horde.maxAlive 120
/azs alerts off
```

`/azs set horde.maxAlive` accepts 1 to 500 and refuses any other value with that range; every other number stays
a file edit. The first time an operator joins a world, AZS sends this guide once as a short chat message, a few
seconds after the join. The two commands in it are clickable. `/azs alerts off` stops these setup alerts for that
operator in that world, `/azs alerts on` turns them back on, and `/azs alerts` with no argument shows the state.
The flags are saved per operator id in the world's `azs_setup_alerts` data; no config key is involved.

With `horde.enabled = true`, `perf.enabled = true` is **recommended**: the far-zombie throttle is what keeps
a night with `horde.maxAlive` zombies cheap, and the horde is the workload it was built for. It is not forced -
every horde rule works with `perf.enabled = false`, just at a higher CPU cost. While the horde is on, the
tool-tier rule (`tools.ironFromDay`, `tools.diamondFromDay`) compares the **night counter** to those day
numbers instead of the world day, so a long-lived world does not hand out diamond tools on night 1.

## The blood moon

A blood moon needs **both** `horde.enabled` and `bloodmoon.enabled`. With either off no `bloodmoon.*` key has
any effect. When both are on, night `bloodmoon.everyNights` (and every multiple of it) is a blood moon.

| key | default | range | meaning |
|---|---|---|---|
| `bloodmoon.enabled` | true | on/off | master switch; needs `horde.enabled` too |
| `bloodmoon.everyNights` | 3 | 2 ~ 10 | every Nth night is a blood moon |
| `bloodmoon.hordeMultiplier` | 2.0 | 1.0 ~ 4.0 | that night's total is the normal total × this |
| `bloodmoon.speedBonus` | 0.20 | 0.0 ~ 1.0 | movement speed bonus; 0.20 = +20 % |
| `bloodmoon.breakMultiplier` | 1.5 | 1.0 ~ 3.0 | break time is divided by this |
| `bloodmoon.toolTierBonus` | 1 | 0 ~ 3 | extra tool tiers, capped at diamond |
| `bloodmoon.armorChance` | 0.5 | 0.0 ~ 1.0 | chance per armor slot; chainmail, iron from night 6 |
| `bloodmoon.bruteChance` | 0.10 | 0.0 ~ 0.5 | Brute share of the spawns |
| `bloodmoon.runnerChance` | 0.15 | 0.0 ~ 0.5 | Runner share of the spawns |
| `bloodmoon.captain` | true | on/off | one Blood Captain per group per blood night |
| `bloodmoon.thunder` | false | on/off | thunder and rain for the night, cleared at sunrise if still ours; off, so a blood moon is only a longer night |
| `bloodmoon.particles` | true | on/off | red dust around nearby blood zombies |
| `bloodmoon.blockSleep` | true | on/off | refuse sleep on a blood night (normal nights are vanilla) |

One draw decides a spawn's variant, so these are the shares a player actually sees: `bruteChance` of the spawns
are Brutes, `runnerChance` are Runners and the rest are normal. `bloodmoon.bruteChance + bloodmoon.runnerChance`
may not exceed 0.8: the sum is corrected (the runner chance is lowered) with a warning, using the same guard as
`perf.midRange` - a key that was already outside its own range warns once and is not chained into a second
correction. `maxAlive` and `spawnPerTick` are **not** scaled
by the multiplier, so a blood moon is a longer fight, not a bigger live cap. Every blood-moon zombie carries
`azs_blood`, the night's blood flag and the per-group Captain flag live in the same `azs_horde` data as the
night counter, and the weather the mod set is remembered there too, so a restart mid-night keeps all three.
