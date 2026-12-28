# Block tags and datapacks

AZS decides what a zombie may break from two block tags:

- `azs:zombie_breakable` — the **allowlist**. A block must be in this tag before any other hardness check
  can pass.
- `azs:never_breakable` — the **denylist**. It wins over the allowlist: a block listed here can never be
  broken by AZS.

On 1.20.1 the files live under the plural `tags/blocks` folder
(`data/azs/tags/blocks/` inside the jar; the 1.21 singular layout is ignored).

## Current contents

`data/azs/tags/blocks/zombie_breakable.json`:

```json
{
  "replace": false,
  "values": [
    "minecraft:dirt",
    "minecraft:coarse_dirt",
    "minecraft:grass_block",
    "minecraft:sand",
    "minecraft:red_sand",
    "minecraft:gravel",
    "minecraft:glass",
    "minecraft:cobblestone",
    "minecraft:stone",
    "#minecraft:planks"
  ]
}
```

`data/azs/tags/blocks/never_breakable.json`:

```json
{
  "replace": false,
  "values": [
    "minecraft:bedrock",
    "minecraft:barrier",
    "minecraft:obsidian",
    "minecraft:crying_obsidian",
    "minecraft:reinforced_deepslate",
    "minecraft:end_portal_frame",
    "minecraft:spawner",
    "minecraft:command_block",
    "minecraft:chain_command_block",
    "minecraft:repeating_command_block",
    "minecraft:structure_block",
    "minecraft:jigsaw",
    "minecraft:light"
  ]
}
```

## Adding or removing blocks with a datapack

A datapack contributes files under the tag's namespace, so the path inside your pack is
`data/azs/tags/blocks/zombie_breakable.json` (or `never_breakable.json`). The pack's own name is not part
of that path.

- **Add to the built-in list:** use `"replace": false`. The values are appended to the entries shipped by
  AZS. For example, to let zombies break deepslate:

  ```json
  {
    "replace": false,
    "values": ["minecraft:deepslate"]
  }
  ```

- **Replace the whole list:** use `"replace": true`. The tag becomes exactly the values in your file. This
  is how a pack removes a shipped entry, because 1.20.1 tags have no negative entries. For example, to stop
  zombies breaking dirt while keeping the rest:

  ```json
  {
    "replace": true,
    "values": [
      "minecraft:coarse_dirt",
      "minecraft:grass_block",
      "minecraft:sand",
      "minecraft:red_sand",
      "minecraft:gravel",
      "minecraft:glass",
      "minecraft:cobblestone",
      "minecraft:stone",
      "#minecraft:planks"
    ]
  }
  ```

The same rule applies to `never_breakable`. Adding a block to `never_breakable` removes it from AZS even if
it is also in `zombie_breakable`, because the never-list is checked first.

## Eligibility order

AZS checks, in this order, and the first match
wins:

1. `AIR` — nothing to break.
2. `UNBREAKABLE` — hardness below zero.
3. `NEVER_LIST` — in `azs:never_breakable`; this overrides the allowlist.
4. `BLOCK_ENTITY` — chests, furnaces and anything else with a block entity are left alone so contents
   cannot be duplicated or voided.
5. `MULTIPART` — doors, beds and other two-part blocks are left alone.
6. `NOT_ALLOWLISTED` — not in `azs:zombie_breakable`; the allowlist is mandatory.
7. `OVER_CAP` — harder than `breaking.hardnessCap`; exactly at the cap is allowed.
8. `ELIGIBLE` — all checks passed.

The cap is the `breaking.hardnessCap` config option (default `5.0`, range `0.0`–`50.0`, see
[config.md](config.md)). A block that is soft but not in the allowlist is still not broken.

## Entity-type tag: `azs:obstacle_breakers`

Which zombie types get the adaptive goal is data-driven. The tag id is `azs:obstacle_breakers`, and 1.20.1
loads entity-type tags from `data/<namespace>/tags/entity_types/` (plural; the 1.21 singular `entity_type/`
layout is not read here). The mod ships only plain zombies:

`data/azs/tags/entity_types/obstacle_breakers.json`:

```json
{
  "replace": false,
  "values": [
    "minecraft:zombie"
  ]
}
```

Husks, drowned and zombie villagers are therefore off by default. To enable one, add a datapack file at
exactly `data/azs/tags/entity_types/obstacle_breakers.json` (the namespace stays `azs`, because that is the
tag being extended). Example pack at `world/datapacks/enable-husks/`:

`data/azs/tags/entity_types/obstacle_breakers.json`:

```json
{
  "replace": false,
  "values": [
    "minecraft:husk"
  ]
}
```

Use `"replace": false` to append to the shipped `minecraft:zombie`, or `"replace": true` to define the whole
list. `/reload` binds the new values, but AZS does not scan already-loaded entities: a zombie that already has
the goal keeps it until it leaves the level, and new joins follow the new tag. There is no bulk
re-attachment pass. Only `Zombie` subclasses are supported; a tagged type that is not a Zombie is ignored,
with one `[AZS]` debug line per type when `debug.logging` is on.

## Entity-type tag: `azs:hunters`

Hunting mode uses its own entity-type tag, `azs:hunters`, at the same plural
`data/<namespace>/tags/entity_types/` path. It ships only plain zombies:

`data/azs/tags/entity_types/hunters.json`:

```json
{
  "replace": false,
  "values": [
    "minecraft:zombie"
  ]
}
```

Add husks, drowned or zombie villagers with the same `"replace": false` / `"replace": true` rules. The tag
only selects which zombies get the hunting goal: with `hunting.enabled = false` (the default) a tagged
zombie still behaves exactly like vanilla. The `/reload` caveat is the same as for `azs:obstacle_breakers`:
already-loaded zombies keep the goal until they leave the level, and new joins follow the new tag. A tagged
type that is not a `Zombie` is ignored with one debug line per type.

## Entity-type tag: `azs:builders`

Pillar building uses its own entity-type tag, `azs:builders`, at the same plural
`data/<namespace>/tags/entity_types/` path. It ships only plain zombies:

`data/azs/tags/entity_types/builders.json`:

```json
{
  "replace": false,
  "values": [
    "minecraft:zombie"
  ]
}
```

The tag only permits building; it does not attach the adaptive goal by itself. Keep the same type in
`azs:obstacle_breakers` as well. With `building.enabled = false` (the default), a tagged obstacle breaker
still behaves exactly like vanilla. Add husks, drowned or zombie villagers with the same
`"replace": false` / `"replace": true` rules and the same `/reload` caveat: already-loaded zombies keep
their existing goal until they leave the level, and new joins follow the new tags.
