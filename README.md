# Adaptive Zombie Survival

A **server-side** Forge mod for Minecraft 1.20.1: zombies stop bumping into your wall and start working out how
to get through it.

## Download

- **Modrinth:** https://modrinth.com/mod/adaptive-zombie-survival
- **Here:** [download/azs-a204635.jar](download/azs-a204635.jar) (version 0.1.0-beta.1), also attached to the
  [latest release](../../releases/latest).
  SHA-256: `15c409057322190b3614beaaa40367546483003bdab2949a40f27a66d53ca689`

This repository holds the release jar and the player documentation only. The source code is not public.
Found a bug? [Open an issue](../../issues/new/choose).

## What it does

A zombie that wants a player it cannot reach no longer just stands there. If the block in its way is one of the
soft blocks AZS allows, it walks up, cracks the block and breaks it — then goes back to hunting the player
behind it. A zombie that is walled out therefore tunnels in, and a player who keeps rebuilding keeps losing
ground.

**A fresh world starts the siege already on.** Block breaking with staircase digging, pillar building, the
nightly horde with its blood moons, zombies carrying real tools, TNT sappers, hunting, closed wooden doors as
legal targets, and far-zombie throttling are enabled out of the box. Breaking itself is bounded on purpose: a
zombie only keeps a player it lost sight of for a limited time, only breaks a limited number of blocks per
target, only touches a small block list, and gives up on anything it is not allowed to break.

- **Pillar building** — a zombie under a raised, unreachable player jumps and stacks cobblestone until it is
  level with them, up to the world's build height rather than a fixed block count, and bridges small gaps and
  fluids on the way. A zombie crowded at the foot of the column steps out to the nearest free cell within three
  blocks and builds from there, and it starts the bridge on the tick it becomes level instead of waiting out
  the stall, probe and cooldown chain.
- **Nightly horde** — every night the world sends a growing horde after your group, with a boss bar, a night
  title, a spawn ring outside your base and a hard limit on how many are alive at once.
- **Blood moon** — every third night the horde is twice the size, faster, better armed and led by a Blood
  Captain, with named, visibly marked Brutes and Runners in the mix.
- **Doors and water** — a closed wooden door is a legal break target again, and once the shared route map is
  on, plain water is a costed route step instead of a wall. Lava, iron doors and every other two-part block
  stay refused.
- **Far-zombie throttling** — zombies far from any player do their own thinking less often, which is what
  keeps a large night cheap.

Each of these also has its own switch and is **on by default**:

- **Tools** — some zombies spawn holding a real pickaxe, axe or shovel, break that material faster, hit harder,
  and later days give better tools. A diamond pickaxe can slowly break obsidian.
- **TNT sappers** — a zombie with a TNT block on its head stops at your wall, hisses, and blows a hole in the
  wall and nothing else: no entity damage, no fire, never obsidian.
- **Hunting** — zombies sense a hidden player through walls at a short range, keep a longer follow range, and
  alert nearby zombies when they find someone.
- **Staircase digging** — a zombie above a bunker digs a staircase down instead of a straight shaft, and drops
  in through a sealed ceiling when the room is only one to three blocks below.

**One switch is off by default: the shared route map.** Turn `flowfield.enabled` on and all zombies hunting
the same group of players share one map of the area, so a whole horde takes the same cheap route round a wall
instead of each one guessing. The door and water prices above apply only while this map is on; a closed wooden
door is a legal target either way while `routing.doors` is on.

Every feature is a switch you can turn off; an untouched install already runs the siege.

## Install

**Server only. Clients need nothing.**

1. A Minecraft **1.20.1** server running **Forge 47.2.0 or newer** (the mod metadata declares `[47.2.0,)` on the
   47.x line).
2. Stop the server and put `azs-a204635.jar` (from [download/](download/) or Modrinth) into the server's `mods/` folder.
3. Start the server. The log shows `[AZS] loaded v0.0.1`.
4. The config file is created on the first world load at `world/serverconfig/azs-server.toml`.

Clients do not need the mod, and an unmodded Forge client is not marked as incompatible. Single-player worlds
work the same way: the same per-world file lives at `saves/<world>/serverconfig/azs-server.toml`.

To give every new world a starting point, put a copy of your edited toml into Forge's `defaultconfigs/` folder.

## Quick start

A new world already runs the siege: breaking (including the block over a zombie's head when the player is
right above it), pillar building from up to 16 blocks away, the nightly horde and blood moons, tools, sappers,
hunting, staircase digging, the closed-door rule and far-zombie throttling. The shared route map, and the water
price that goes with it, stay off until you set `flowfield.enabled` to true. Check what is running from chat or
the server console:

```
/azs status
```

Want it calmer, or want the shared route map? Each switch takes `true` or `false`, in the toml (stop the
server first) or live:

```
/azs set horde.enabled false
/azs set building.enabled false
/azs set tools.enabled false
/azs set sappers.enabled false
/azs set flowfield.enabled true
```

`/azs status` prints the switches, the night number and how many AZS zombies are alive. Then:

```
/azs night start                 start a normal horde night now
/azs horde 20                    spawn 20 horde zombies on the ring around you
/azs hut dirt                    build a small test hut around you, with a doorway
/azs spawn sapper 3              spawn three sappers 8-12 blocks in front of you
/azs clear                       remove every AZS zombie, no drops
```

`/azs set` accepts true/false switches and one number, `horde.maxAlive`, and writes them to `azs-server.toml`
immediately, so they take effect on the next tick without a restart. The other numbers
(`horde.totalPerNight`, `tools.chance`, …) are edited in the file while the world is stopped.

The first time an operator joins a world, AZS sends one short message about `horde.maxAlive`: what it is, a
rough guide by server power, and how to change it. `/azs alerts off` stops that message for you, `/azs alerts on`
turns it back on, and `/azs alerts` shows the state. The guide is also in
[docs/config.md](docs/config.md#choosing-hordemaxalive).

## Configuration

There are 107 keys in one SERVER config file. On a dedicated server it is
`world/serverconfig/azs-server.toml`; for a single-player world, `saves/<world>/serverconfig/azs-server.toml`.
The file is created the first time the world loads.

- Edit it with the world stopped: Forge reads a SERVER config when the world loads.
- Out-of-range values are corrected while the file is read, and Forge logs the correction.
- A world keeps the values it already saved, so a changed default does not reach an existing world until you
  set that key yourself (or remove it).
- `/azs set <key> <true|false>` writes one switch and applies it right away.

Full option reference, including valid ranges and the rules between keys: [docs/config.md](docs/config.md).

<!-- config-table:start -->
| Key | Default | What it does |
| --- | --- | --- |
| `breaking.enabled` | `true` | Master switch for block breaking. |
| `breaking.drops` | `true` | Drop vanilla loot when a block is broken without a tool. |
| `breaking.hardnessCap` | `5.0` | Backstop hardness; the block allowlist is still required. |
| `breaking.ticksPerHardness` | `80` | Break duration = block hardness x this value. |
| `breaking.minTicks` | `40` | Lower clamp of the break duration. |
| `breaking.maxTicks` | `600` | Upper clamp of the break duration. |
| `breaking.maxActivePerDimension` | `16` | Maximum simultaneous breakers per dimension; 0 means no zombie may start breaking. |
| `breaking.digDown` | `true` | Allow a tagged zombie to dig a staircase down to a player below. |
| `breaking.maxDigDepth` | `16` | Maximum stair steps in one dig attempt. |
| `breaking.digHorizontalRange` | `12` | How far sideways (blocks) a dig may start; a running attempt keeps its 4-block checks, and 4 is the old rule. |
| `breaking.digTeamSize` | `4` | Most zombies that may dig for one player at once; 0 means no limit. |
| `breaking.digResume` | `true` | When a dig attempt ends on breaking.maxDigDepth and the target is still below, start a fresh attempt from where the zombie stands once breaking.digResumeCooldownTicks have passed; off keeps the attempt a dead end. |
| `breaking.digResumeCooldownTicks` | `40` | Ticks a zombie waits before the next dig attempt after a depth cap, a NO_SLOT or a busy shaft cell. |
| `breaking.breakUp` | `true` | Let a zombie break the solid block over its head (feet+2) when its target is at least 2 above and it is within building.maxPillarReach, then keep climbing to it. |
| `protection.enabled` | `true` | Respect mobGriefing, spawn protection, protection events and protection.neverBreak for every AZS break, blast and placement. |
| `protection.neverBreak` | `[]` | Block ids or #tags AZS must never break or replace. |
| `tools.enabled` | `true` | Master switch for zombie hand tools. |
| `tools.chance` | `0.25` | Chance a tool-user zombie is given a tool on spawn. |
| `tools.ironFromDay` | `3` | First day iron tools appear. |
| `tools.diamondFromDay` | `7` | First day diamond tools appear. |
| `tools.diamondBreaksObsidian` | `true` | Allow a diamond+ pickaxe to break obsidian slowly. |
| `tools.maxHardTicks` | `1200` | Upper clamp for the diamond-on-hard-block break duration. |
| `sappers.enabled` | `true` | Master switch for TNT sappers. |
| `sappers.chance` | `0.05` | Chance a sapper-tagged zombie is given a TNT head on spawn. |
| `sappers.fuseTicks` | `40` | Fuse ticks before a sapper detonates its own blast. |
| `sappers.radius` | `3` | Blast radius in blocks. |
| `sappers.maxBlocks` | `40` | Maximum blocks broken by one blast. |
| `sappers.maxResistance` | `6.0` | Blast-resistance cap; harder blocks (obsidian at 1200) never break. |
| `sappers.triggerRange` | `2` | How close the blocking cell must be to arm a fuse. |
| `sappers.maxFusesPerDimension` | `4` | Maximum simultaneous fuses per dimension. |
| `building.enabled` | `true` | Master switch for pillar building. |
| `building.maxHeight` | `0` | Maximum cobblestone placed in one pillar attempt; 0 = no AZS cap, so a pillar builds until it is level with its target or the world's build height. |
| `building.maxPillarReach` | `16` | How far horizontally (blocks) a zombie may stand from its target and still start a pillar. |
| `building.stepOut` | `true` | When a pillar is refused only because another entity occupies its start cell, walk to the nearest free standing cell within 3 blocks and build from there. |
| `building.maxBridgeLength` | `16` | Maximum cobblestone placed in one bridge attempt. |
| `building.bridgeOverFluids` | `true` | Allow bridge blocks to replace water or lava in the next floor cell. |
| `building.bridgeAfterPillar` | `true` | Start the bridge on the tick a pillar becomes level with its target instead of waiting for the stall, probe and cooldown chain. |
| `building.maxBlocksPerTargetPerMinute` | `0` | Rolling per-target building limit; 0 = no limit (default). |
| `building.maxActivePerDimension` | `40` | Maximum simultaneous pillar builders per dimension that still hold a slot; 0 disables building. |
| `building.slotReleaseBlocks` | `15` | Blocks an attempt may place before it releases its building slot and keeps building; 0 never releases (old behaviour). |
| `building.maxTotalPerDimension` | `120` | Hard cap on builders still building per dimension, released slots included. |
| `building.retargetCooldownTicks` | `20` | Cooldown after a build attempt ends because the target moved, instead of ai.giveUpCooldownTicks. |
| `ai.thinkIntervalTicks` | `10` | Ticks between AI decisions. |
| `ai.stuckTicks` | `20` | Ticks without progress before the zombie is considered stuck. |
| `ai.repathCooldownTicks` | `40` | Minimum ticks between path recalculations. |
| `ai.giveUpCooldownTicks` | `600` | Ticks to give up on an unreachable target. |
| `ai.maxBlocksPerTargetPerMinute` | `0` | Rate limit for blocks broken per target per minute; 0 = no limit (default). |
| `ai.targetMemoryTicks` | `600` | Ticks a zombie keeps hunting a player it lost sight of; 0 = vanilla behaviour. |
| `ai.drownedKeepAbilities` | `true` | A zombie that turns into a Drowned keeps its AZS goals, horde membership and blood-moon looks; natural Drowned are never touched. |
| `ai.swimSpeedBonus` | `1.0` | Swim speed bonus for AZS zombies: 1.0 = +100 %, 0 = off. |
| `hunting.enabled` | `true` | Master switch for sense and pack hunting. |
| `hunting.senseRange` | `24` | Hidden-player sensing range; 0 means line of sight only. |
| `hunting.followRange` | `64` | FOLLOW_RANGE applied to hunting zombies on join. |
| `hunting.scanIntervalTicks` | `20` | Minimum ticks between hunting scans. |
| `hunting.packAlertRange` | `16` | Pack-alert radius; 0 disables pack alerts. |
| `hunting.packAlertMax` | `4` | Maximum hunters alerted at once; 0 disables pack alerts. |
| `flowfield.enabled` | `false` | Master switch for the shared route map (one flow field per player group). |
| `flowfield.radius` | `48` | Horizontal half-size of the sampled map box around a group's centre. |
| `flowfield.verticalRange` | `16` | Vertical half-size of the sampled map box around a group's centre. |
| `flowfield.refreshTicks` | `20` | Ticks between two rebuilds of the same group's map. |
| `flowfield.nodeBudgetPerTick` | `20000` | Nodes one map build may process per server tick (scan cells and queue pops share it). |
| `flowfield.breakCostPerHardness` | `6` | Added move cost per hardness point of a cell the route must break. |
| `flowfield.maxFall` | `3` | Deepest straight drop the map treats as a move. |
| `flowfield.groupRadius` | `32` | Maximum distance between two players that share one map. |
| `routing.water` | `true` | Let the route map cross plain water (never lava); off keeps every fluid a wall. |
| `routing.waterCost` | `30` | Route cost of one water cell (a normal walking step is 10). |
| `routing.maxWaterRun` | `6` | Longest fully submerged straight run the route may require; longer runs stay blocked. |
| `routing.doors` | `true` | Price closed wooden doors, fence gates and wooden trapdoors as one door step instead of their hardness; they are still broken through the normal break path. |
| `routing.doorCost` | `20` | Extra route cost of one closed wooden door, on top of a normal walking step. |
| `perf.enabled` | `true` | Master switch for far-zombie throttling and goal trimming; NEAR zombies are never throttled. |
| `perf.nearRange` | `24` | Distance band (blocks) that is never throttled: every tick, exactly as before. |
| `perf.midRange` | `48` | Distance band (blocks) that thinks every perf.midInterval ticks; must be >= perf.nearRange. |
| `perf.midInterval` | `2` | Ticks between our per-zombie work for MID zombies, staggered by entity id. |
| `perf.farInterval` | `10` | Ticks between our per-zombie work for FAR zombies, staggered by entity id. |
| `perf.bandRefreshTicks` | `20` | Ticks between two nearest-player distance samples for one zombie. |
| `perf.trimGoals` | `true` | Remove vanilla goals that do nothing in a siege from obstacle breakers (only with perf.enabled). |
| `horde.enabled` | `true` | Master switch for the nightly horde; every other horde key only applies while it is on. |
| `horde.totalPerNight` | `400` | Zombies in a full-strength night; the early nights scale this down. |
| `horde.firstNightFraction` | `0.25` | Fraction of totalPerNight on night 1; rises linearly to 1.0 on horde.fullAtNight. |
| `horde.fullAtNight` | `7` | Night on which the horde reaches its full horde.totalPerNight size. |
| `horde.maxAlive` | `200` | Maximum horde zombies alive at once per group; the rest are spawned as earlier ones die. |
| `horde.spawnPerTick` | `4` | Maximum horde zombies spawned per group per tick. |
| `horde.minRadius` | `24` | Inner radius of the spawn ring around a group player. |
| `horde.maxRadius` | `48` | Outer radius of the spawn ring; must be at least horde.minRadius + 8. |
| `horde.caveSpawn` | `true` | When a group player is at least 16 blocks below the surface at their x/z, place part of that player's spawns in a cave within 12 blocks of their y instead of on the surface; a column with no valid cave cell falls back to its surface. |
| `horde.caveSpawnFraction` | `0.5` | Fraction of the spawns for a deep player that are placed underground; the rest stay on the surface. |
| `horde.groupRadius` | `64` | Maximum distance between two players that share one horde. |
| `horde.showBossBar` | `true` | Show one boss bar per horde with the remaining count. |
| `horde.showTitle` | `true` | Show the night-start title and subtitle. |
| `bloodmoon.enabled` | `true` | Master switch for the blood moon; it needs horde.enabled as well. |
| `bloodmoon.everyNights` | `3` | Every Nth night is a blood moon; night 3 with the default. |
| `bloodmoon.hordeMultiplier` | `2.0` | That night's horde size is horde total x this value; maxAlive and spawnPerTick stay. |
| `bloodmoon.speedBonus` | `0.20` | Movement speed bonus for blood-moon zombies; 0.20 = +20 %. |
| `bloodmoon.breakMultiplier` | `1.5` | Blood-moon zombies break blocks this many times faster. |
| `bloodmoon.toolTierBonus` | `1` | Tool tiers a blood-moon zombie gains on top of the night tier, capped at diamond. |
| `bloodmoon.armorChance` | `0.5` | Chance per armor slot of a blood-moon zombie; chainmail, iron from night 6. |
| `bloodmoon.bruteChance` | `0.10` | Chance a blood-moon spawn is a Brute; bruteChance + runnerChance <= 0.8. |
| `bloodmoon.runnerChance` | `0.15` | Chance a blood-moon spawn is a Runner; bruteChance + runnerChance <= 0.8. |
| `bloodmoon.captain` | `true` | One Blood Captain per group on a blood-moon night. |
| `bloodmoon.thunder` | `false` | Thunder and rain for the whole blood-moon night, cleared at sunrise if still ours; off by default, so a blood moon is only a longer night. |
| `bloodmoon.particles` | `true` | Red dust around nearby blood-moon zombies, at most every 20 ticks. |
| `bloodmoon.looks.brute` | `true` | Brutes get a red visible name and angry-villager particles; stats and drops are unchanged. |
| `bloodmoon.looks.runner` | `true` | Runners get a yellow visible name and a cloud trail while moving; stats are unchanged. |
| `bloodmoon.looks.captain` | `true` | Captains get a gold visible name and a black-and-red banner in the offhand. |
| `bloodmoon.blockSleep` | `true` | Refuse sleep on a blood-moon night; the bed still becomes the respawn point. |
| `commands.enabled` | `true` | Master switch for the /azs test command tree; while it is false every /azs command refuses with a red message, so a change applies on the next command (no restart). |
| `profile` | `STANDARD` | Behaviour profile. |
| `debug.logging` | `false` | Enable per-action end lines and the periodic summary line. |
| `debug.summaryIntervalTicks` | `600` | Ticks between debug summary lines. |
<!-- config-table:end -->

## `/azs` commands

The command tree is op-only (permission level 2) and works from chat or the server console. It is on by
default; set `commands.enabled` to `false` to make every `/azs` command refuse while the tree stays
registered.

| Command | What it does |
| --- | --- |
| `/azs` | Print the command list. |
| `/azs status` | Show the main switches, the night number, whether a night is active, the next blood moon and the AZS zombie count. |
| `/azs set <key> <true\|false>` | Write one true/false switch to `azs-server.toml` and apply it. Suggests every switch; a number key or an unknown key is refused with a red line. |
| `/azs set horde.maxAlive <n>` | Change the per-group live cap (1-500) in `azs-server.toml` and apply it; the next horde tick uses it. A value outside the range is refused with the range. |
| `/azs alerts [on\|off]` | Show, stop or restart the one-time first-join alert about `horde.maxAlive` for you, in this world. No argument shows the state. |
| `/azs night start` | Start a normal horde night now (sets dusk, bumps the night counter). |
| `/azs night start normal` | Same as above. |
| `/azs night start blood` | Start the next night as a blood moon; refused when `horde.enabled` or `bloodmoon.enabled` is off. |
| `/azs night end` | Sunrise now: every horde zombie is swept without drops and without dying. |
| `/azs night set <n>` | Set the night counter to `n` and say what the next night will be. |
| `/azs spawn <type> [count]` | Spawn 1-200 zombies 8-12 blocks in front of you: `normal`, `sapper`, `brute`, `runner` or `captain`. Brute, Runner and Captain need a blood moon. |
| `/azs horde <count>` | Spawn 1-200 horde-shaped zombies on the normal spawn ring around you. |
| `/azs clear` | Discard every AZS zombie, no drops, and cancel their running breaks. |
| `/azs hut <dirt\|cobblestone\|stone>` | Build a 5×5×3 test hut around you from that material, with a doorway on the side you are looking at. |

Commands that need a position (`/azs spawn`, `/azs horde`) refuse when they are run from the server console.

## Protection

Every AZS break, blast and placed block goes through the same four rules. Any one of them denies it:

1. **`mobGriefing`** — with the gamerule off, AZS breaks nothing, blows nothing up and places nothing. Turning
   it off mid-break cancels the running break.
2. **Spawn protection** — spawn protection follows the server, dedicated servers only, like vanilla: inside the
   world spawn's `spawn-protection` radius (overworld only) nothing is touched, and only while the radius is
   above 0 and the server has at least one op — the same gate `DedicatedServer.isUnderSpawnProtection` uses. A
   single-player or LAN world protects nothing from a zombie, exactly as it protects nothing from a player, so
   a base built near the world spawn is fair game. A radius of 0 protects nothing on any server.
3. **Protection mods** — AZS asks Forge's per-block mob-destroy hook (`LivingDestroyBlockEvent`) twice per
   break: once to ask permission, once immediately before the block is destroyed. A claim mod such as FTB
   Chunks or Open Parties and Claims can therefore veto one block for one zombie; the block stays, the crack
   overlay is cleared and the zombie gives up on it. Placement asks `BlockEvent.EntityPlaceEvent`.
4. **`protection.neverBreak`** — a list of block ids and `#tags` AZS must never break or replace. It defaults to
   empty and it wins over the allowlist.

Independently of those four, AZS never breaks a block outside the `azs:zombie_breakable` tag, never breaks
anything in `azs:never_breakable` (bedrock, barriers, spawners, command blocks, …), never breaks a block with a
block entity (chests, furnaces, …), never breaks a two-part block (beds, the other door halves), and never
breaks anything harder than `breaking.hardnessCap`.

Two shapes are the documented exceptions, each behind its own switch and both still broken through the normal
break path: **obsidian and crying obsidian**, which only a diamond-or-better pickaxe breaks slowly with
`tools.enabled` and `tools.diamondBreaksObsidian` both on, and a **closed wooden door**, which becomes a legal
break target while `routing.doors` is on (on by default, so a new world allows it). Iron doors stay refused in
both cases.

Both block lists are datapack tags, so you can add or replace them per world: see
[docs/datapacks.md](docs/datapacks.md). The zombie types that get the adaptive goal come from the
`azs:obstacle_breakers` entity-type tag, which ships with plain zombies only.

`protection.enabled` (default `true`) is the master switch for all four rules. Turning it **off** restores the
behaviour of a build without protection checks: only the block allowlist and the hardness cap remain.

## Compatibility

Known and supported:

- **Minecraft 1.20.1 with Forge 47.2.0 or newer.** The metadata range starts at 47.2.0; the release jar has
  been run as a real dedicated server on **47.2.0** and **47.4.28**, each with a fresh world and a restart of
  that world.
- **Unmodded clients.** AZS is server-side only: no client content, no network channel, no registry object. A
  headless vanilla 1.20.1 client joins and plays through the automated play-test scenarios.
- **Vanilla gamerules and protection mods**, as described under [Protection](#protection).
- **Datapacks** that extend or replace the block and entity-type tags.

Not tested, and no promises: other 47.x Forge builds, real kitchen-sink or zombie-focused modpacks, other AI or
pathfinding mods that also attach goals to zombies, and a client that installs AZS while the server does not
have it.

## Known limits

- **The nightly horde and the blood moon run in the overworld only.** Breaking, tools, sappers, hunting,
  building, digging and the route map work in every dimension.
- **Zombies do not change size.** Minecraft 1.20.1 has no per-entity scale, so Brutes, Runners and Captains
  differ in health, speed, damage, armour and effects — never in model size.
- **Beds are never broken, and a closed wooden door only while `routing.doors` is on.** Every other
  two-part block is left alone by design, and iron doors stay refused even with the switch on.
- **No client mod means no custom sounds, models or HUD.** Feedback is labels, boss bars, titles, particles and
  chat lines.
- **Config values are per world.** An existing world keeps what it saved, so a world created before these
  defaults still runs the old values its file holds; a new default only applies to keys that are not already
  in the file — set the key yourself, or remove it, to pick the new default up.

## More documentation

- [docs/config.md](docs/config.md) — every option, its default, its range and how the keys interact.
- [docs/datapacks.md](docs/datapacks.md) — the block tags and the entity-type tags.

## License

All Rights Reserved, Copyright (c) 2026 RealRren. Free to download and use on servers and in modpacks; no
re-uploading, no selling, and no modified re-releases without permission. See [LICENSE](LICENSE).
