# Blocks, Traits, Multi-Blocks, Voxel Shapes, Items & Entities

Source: Official Mojang docs (`AddCustomItems.md`, `intro-block-traits.md`, `multi-blocks.md`, `VoxelShapes.md`, `IntroductionToEntityProperties.md`, `Update1.26.0.md`–`Update1.26.50.md`).

## Block Traits

Traits let custom blocks inherit vanilla block states under `description.traits`:

| Trait | Enabled State(s) | Use Case |
| :--- | :--- | :--- |
| `minecraft:placement_direction` | `minecraft:cardinal_direction`, `minecraft:facing_direction`, `minecraft:sixteen_way_rotation` | Furnaces, directional blocks, 16-way rotated blocks (`0..15`). |
| `minecraft:placement_position` | `minecraft:block_face`, `minecraft:vertical_half` | Slabs, trapdoors, face-attached blocks. |
| `minecraft:connection` | `minecraft:cardinal_connections` | Fence/wall-like connecting blocks (1.21.130+, check experimental toggle). |
| `minecraft:multi_block` | `minecraft:multi_block_part` | Doors, beds, lampposts, multi-tile blocks (2–4 parts). |

> **Rule**: `minecraft:multi_block` cannot be combined with any other trait except `minecraft:placement_direction` enabling `minecraft:cardinal_direction`.

## Multi-Blocks (1.26.40 vertical, 1.26.50 horizontal)

```json
{
  "format_version": "1.26.50",
  "minecraft:block": {
    "description": {
      "identifier": "custom:light_post",
      "traits": {
        "minecraft:multi_block": {
          "enabled_states": ["minecraft:multi_block_part"],
          "parts": 4,
          "direction": "up"
        }
      }
    },
    "components": {}
  }
}
```

- `parts`: optional integer `2` to `4` (default `2`). State `minecraft:multi_block_part` runs `0` to `parts - 1`.
- Vertical directions (`up`/`down`) are stable at `format_version >= "1.26.40"`.
- Horizontal directions (`north`/`south`/`east`/`west`) are stable at `format_version >= "1.26.50"`. Cross-chunk placements delay until both chunks load.
- **1.26.50 update**: `minecraft:block_entity` restriction on multi-blocks was **removed** — each part owns its own block entity by design.
- In Script API, breaking any part fires a single `BlockComponentBlockBreakEvent`; inspect all parts via `block.getParts()`. `Dimension.fillBlocks` also supports multi-blocks in 1.26.50.
- Use `minecraft:multi_block_feature` to place multi-blocks during world generation.
- Restrictions: cannot combine with `minecraft:connection`, `minecraft:placement_position`, or `n_way_visual_rotation` in `minecraft:geometry`.

## Voxel Shapes (`BP/shapes/`)

- Define reusable **Axis-Aligned Bounding Boxes (AABBs)** in `BP/shapes/*.json`.
- Used in two places:
  1. **Collision**: referenced by `minecraft:collision_box` instead of inline boxes.
  2. **Face Culling**: referenced by block culling rules (`culling_shape` released in 1.26.30) to skip hidden adjacent faces.
- Example mental model: full cube = one `16×16×16` box, slab = one `16×8×16` box, stairs = two boxes.

## Custom Blocks — Notable 1.26.x Additions

- `minecraft:sound` block component promoted out of experimental (1.26.50).
- `minecraft:block_entity` / `BlockDynamicPropertiesComponent` / `ItemBlockDynamicPropertiesComponent` / `BlockInstrumentComponent`.
- Snow logging released out of experimental (1.26.30).
- Vanilla fences, stairs, chorus plants, fire, thin fences, and trip wire now expose connection & corner block states (1.26.50).
- `minecraft:tags` breaking change rolled out in 1.26.20 — use the modern tag definition format.

## Custom Items

Minimal behavior pack item (`BP/items/goo.json`):

```json
{
  "format_version": "1.26.0",
  "minecraft:item": {
    "description": {
      "identifier": "demo:goo"
    },
    "components": {
      "minecraft:max_stack_size": 16,
      "minecraft:icon": "demo:goo",
      "minecraft:display_name": {
        "value": "item.demo:goo.name"
      }
    }
  }
}
```

- Register the texture shortname in `RP/textures/item_texture.json` under `texture_data`.
- For localization, point `minecraft:display_name.value` at a `.lang` key (see `mcbe-addon-localization` skill).
- Custom item cooldowns, wearable/max stack updates, and custom projectiles (released in 1.26.30) are all stable.

## Entity Properties (BP -> RP sync)

Entity Properties replace abusive workarounds (like hijacking `minecraft:is_baby` for custom state). Persisted automatically across save/load. Four types: `int`, `float`, `bool`, `enum`.

```json
"properties": {
  "custom:open_windows": { "type": "int", "range": [0, 4], "default": 0 },
  "custom:fuel": { "type": "float", "range": [0.0, 30.0], "default": "math.random(20, 25)" },
  "custom:engine_on": { "type": "bool", "default": false },
  "custom:gear": {
    "type": "enum",
    "values": ["park", "reverse", "neutral", "drive"],
    "default": "park",
    "client_sync": true
  }
}
```

- Set `"client_sync": true` to read in Resource Pack Molang (animations / render controllers).
- Modify properties inside entity `events` using `set_property`.

## Entity JSON Validation — Breaking Changes in 1.26.50+

Raising an entity's `format_version` to `1.26.50` or higher enforces strict schemas. Entities **fail to load** if invalid fields remain!

Stricter schemas apply to:
- Actor components: `minecraft:anger_level`, `minecraft:barter`
- AI components: `minecraft:boss`, `minecraft:collision_box`, `minecraft:damage_over_time`, `minecraft:exhaustion_values`, `minecraft:flocking`, `minecraft:game_event_movement_tracking`, `minecraft:grows_crop`, `minecraft:home`, `minecraft:trade_table`, `minecraft:physics`, `minecraft:tamemount`, `minecraft:preferred_path`

Specific migration rules:
- `minecraft:interact`: `interactions`, `spawn_entities`, and `play_sounds` **must be arrays**.
- `minecraft:projectile`: alternate field names removed:
  - `spawn_chance.first_spawn_chance` & `second_spawn_chance` → floats `0.0..1.0`
  - `anchor` → string enum: `"origin"`, `"eye_height"`, or `"middle"` (NOT integer)
  - `impact_damage.damage` → object `{ "min": ..., "max": ... }`
  - `mob_effects.effects` → array of mob effect instances
- `minecraft:behavior.ranged_attack`: adds `in_range_movement_mode` (`"hold_position"` or `"follow_target"`); `attack_range` (float range) replaces `attack_radius_min` and `attack_radius`.
- `minecraft:behavior.follow_mob`: stricter schema; interrupts navigation when goal stops or component group is removed.

## Custom Dimensions (1.26.50)

- Custom dimensions JSON promoted out of experimental.
- Optional `minecraft:default_biome` component (custom dimensions **only** — using it on vanilla dimensions emits a content error).
- Under the experimental toggle, heights can span `-512` to `512`.
