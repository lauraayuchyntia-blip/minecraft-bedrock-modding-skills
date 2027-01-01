# Pack Structure & Manifest Reference

Source: Official Mojang docs (`ComprehensivePackContents.md`, `MinecraftFileExtensions.md`, `BehaviorPack.md`, `ResourcePack.md`, `AddonDevelopmentWorkflow.md`, `Update1.26.40.md`, `Update1.26.50.md`).

## File Extensions

| Extension | Purpose |
| :--- | :--- |
| `.mcaddon` | ZIP archive containing one or more `.mcpack` folders/archives (typically BP + RP). |
| `.mcpack` | ZIP archive of a single pack's **contents** (must contain `manifest.json` at archive root). |
| `.mcworld` | Exported Minecraft world archive. |
| `.mctemplate` | World template archive (supports base game versioning). |
| `.mcstructure` | Saved structure template file (placed in `BP/structures/`). |
| `.mcmeta` | Metadata file used alongside certain textures/assets. |
| `.mcproject` | Creator Tools project archive. |

> **1.26.40 Packaging Note**: Pack files are compressed and stored in archives; duplicate raw files previously included in `behavior_pack` and `resource_pack` folders were removed to improve performance.

## Comprehensive Behavior Pack (BP)

Only `manifest.json` is required.

```text
my_behavior_pack/
├── manifest.json                 # REQUIRED
├── pack_icon.png
├── animation_controllers/        # Server-side animation controllers
├── animations/                   # Server-side animations (event/command triggers)
├── blocks/                       # Custom block definitions (*.json)
├── cameras/presets/              # Custom camera presets
├── dialogue/                     # NPC dialogue scenes (*.json)
├── entities/                     # Server-side entity definitions (*.json)
├── feature_rules/                # Biome placement rules for features
├── features/                     # World generation features (ores, trees, multi-blocks)
├── functions/                    # *.mcfunction files + tick.json
├── item_catalog/                 # crafting_item_catalog.json
├── items/                        # Custom item definitions (*.json)
├── loot_tables/                  # Entities/blocks/chests loot tables
├── recipes/                      # Crafting, furnace, smithing, brewing recipes
├── scripts/                      # Script API JS/TS compiled entry (e.g., main.js)
├── shapes/                       # Voxel shape AABB definitions (*.json)
├── spawn_rules/                  # Natural spawning rules (*.json)
├── structures/                   # *.mcstructure files
├── texts/                        # languages.json + en_US.lang + <locale>.lang
└── trading/                      # Villager/wandering trader tables
```

## Comprehensive Resource Pack (RP)

```text
my_resource_pack/
├── manifest.json                 # REQUIRED
├── pack_icon.png
├── animation_controllers/        # Client animation controllers (MERGES)
├── animations/                   # Client animations (MERGES)
├── attachables/                  # Custom worn armor / held item visuals
├── entity/                       # Client entity definitions (OVERWRITES vanilla!)
├── fogs/                         # Custom fog definitions
├── materials/                    # Material files (MERGES)
├── models/entity/                # Blockbench geometry (*.geo.json)
├── particles/                    # Snowstorm particle effects (*.json)
├── render_controllers/           # Render controllers (MERGES)
├── sounds/                       # Sound assets (.ogg/.fsb) + sound_definitions.json
├── sounds.json                   # Entity/block sound event mapping
├── texts/                        # languages.json + *.lang
├── textures/                     # PNGs + terrain_texture.json + item_texture.json + flipbook_textures.json
└── ui/                           # JSON UI overrides
```

## Manifest Template (BP with Script API v2.10.0)

```json
{
  "format_version": 2,
  "header": {
    "name": "My Add-On BP",
    "description": "Behavior Pack for Bedrock 1.26.50+",
    "uuid": "<UUIDv4-HEADER-BP>",
    "version": [1, 0, 0],
    "min_engine_version": [1, 26, 50]
  },
  "modules": [
    {
      "type": "data",
      "uuid": "<UUIDv4-DATA-BP>",
      "version": [1, 0, 0]
    },
    {
      "type": "script",
      "language": "javascript",
      "entry": "scripts/main.js",
      "uuid": "<UUIDv4-SCRIPT-BP>",
      "version": [1, 0, 0]
    }
  ],
  "dependencies": [
    {
      "uuid": "<UUIDv4-HEADER-RP>",
      "version": [1, 0, 0]
    },
    {
      "module_name": "@minecraft/server",
      "version": "2.10.0"
    },
    {
      "module_name": "@minecraft/server-ui",
      "version": "2.2.0"
    }
  ]
}
```

## Pack Settings (1.26.50)

Add-Ons support custom pack settings, including **multiselect** settings added in 1.26.50:
- Query selected options in Molang with `query.is_pack_setting_selected`.
- Read in `@minecraft/server` beta via `world.getPackSettings()` and listen via `PackSettingsChangeAfterEvent.settingValue` (returns `string[]` for multiselect).
