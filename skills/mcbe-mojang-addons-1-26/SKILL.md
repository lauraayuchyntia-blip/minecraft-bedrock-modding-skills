---
name: mcbe-mojang-addons-1-26
description: >-
  Build, edit, validate, and debug official Minecraft: Bedrock Edition Add-Ons
  (Behavior Packs, Resource Packs, manifest.json, blocks, multi-blocks, block traits,
  voxel shapes, items, entities, entity properties/events, Molang, animations,
  render controllers, and 1.26.x strict JSON schemas). Based directly on official
  Mojang MicrosoftDocs/minecraft-creator documentation up to 1.26.50.
---

# Minecraft Bedrock Official Add-Ons (1.26.x)

Use this skill whenever developing, updating, or troubleshooting official Minecraft:
Bedrock Edition Behavior Packs (BP), Resource Packs (RP), or `.mcpack` / `.mcaddon`
archives following Mojang's 1.26.x creator specifications.

## Core Principles

1. **Format versions matter strictly**: `manifest.json` uses `"format_version": 2`.
   Content files (blocks, items, entities, atmosphere, biomes) declare their own
   string `format_version` (e.g. `"1.26.40"`, `"1.26.50"`). Bedrock fails silently
   or rejects content when schemas do not match the declared `format_version`.
2. **Overwrite vs Merge in Resource Packs**:
   - **Overwrite** vanilla: client entity definitions (`RP/entity/*.json`). Copy the
     full vanilla definition from `Mojang/bedrock-samples` and extend it.
   - **Merge** with vanilla: animations, animation controllers, render controllers,
     geometry (`models/entity/*.geo.json`), materials, particles. Only add your custom
     namespaced files.
3. **Always use unique namespaces & UUIDs**: Never use `minecraft:` for custom IDs,
   entity properties, block states, or custom components. Generate fresh UUIDv4 values
   for every `header.uuid` and `modules[].uuid`.
4. **Always enable Content Log while testing**: Check the in-game Content Log GUI or
   log file (`%APPDATA%\Minecraft Bedrock\logs\` on Windows 1.21.120+) before packaging.
5. **1.26.50 strict entity validation**: Raising an entity's `format_version` to
   `1.26.50+` activates strict JSON validation across many components, AI goals, and
   `minecraft:projectile`. Validate before bumping.

## Workflow

1. Plan pack structure and check [pack-structure-and-manifest.md](./references/pack-structure-and-manifest.md).
2. Write BP/RP JSON definitions using [blocks-items-entities.md](./references/blocks-items-entities.md).
3. Author Molang expressions, animations, and render controllers using
   [molang-and-visuals.md](./references/molang-and-visuals.md).
4. Validate against Mojang tools (`mctools.dev` / `Mojang/minecraft-creator-tools`)
   and debug using [troubleshooting-and-content-log.md](./references/troubleshooting-and-content-log.md).
5. Package the **contents** of each pack folder (not the outer folder itself) into
   `.mcpack`, and bundle BP + RP `.mcpack` files into `.mcaddon`.

## Reference Guides

- [Pack Structure & Manifest](./references/pack-structure-and-manifest.md)
- [Blocks, Traits, Multi-Blocks, Voxel Shapes, Items & Entities](./references/blocks-items-entities.md)
- [Molang, Animations & Render Controllers](./references/molang-and-visuals.md)
- [Troubleshooting, Content Log & MCTools](./references/troubleshooting-and-content-log.md)
