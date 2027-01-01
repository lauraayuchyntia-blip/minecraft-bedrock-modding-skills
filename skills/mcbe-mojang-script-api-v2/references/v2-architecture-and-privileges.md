# Script API V2 Architecture, Privileges & Version Matrix

Source: Official Mojang docs (`scripting/v2-overview.md`, `scripting/execution-privilege.md`, `scripting/versioning.md`, `Update1.26.0.md`–`Update1.26.50.md`).

## Version Matrix

### Stable `@minecraft/server` 2.x (1.26.x releases)

| Bedrock Version | `@minecraft/server` (stable) | Other Notable Releases |
| :--- | :--- | :--- |
| 1.26.10 | `2.6.0` | Camera splines & attachToEntity, Aim Assist, TickingAreaManager, EntityHeal/HurtBefore/Pickup/Drop events |
| 1.26.20 | `2.7.0` | `Entity.addItem`, `BiomeTypes`, `ClientSystemInfo.locale`, `@minecraft/common` 1.3.0 |
| 1.26.30 | `2.8.0` | `@minecraft/server-ui` `2.1.0`, `Player.nameplateDepthTested` / `nameplateRenderDistance` |
| 1.26.40 | `2.9.0` | `Block.getParts`, `Dimension.calculateClosestBiomeFromSeed`, `EffectTypes.getAll`, `PlayerStart/CancelBreakingBlockAfterEvent`, `SoundInstance.stop` |
| 1.26.50 | `2.10.0` | `@minecraft/server-ui` `2.2.0`, `@minecraft/server-graphics` `1.0.0`, `SoundDurationInfo`, `World.soundDefinitionRegistry`, `Dimension.cloneBlocks`, `Camera.addShake`, `Player.fogSettings`, `BlockDynamicPropertiesComponent` |

### Earlier Stable `@minecraft/server` 1.x Reference

| `@minecraft/server` | Bedrock Product Version |
| :--- | :--- |
| `1.11.0` | 1.21.0 |
| `1.13.0` | 1.21.20 |
| `1.14.0` | 1.21.30 |
| `1.15.0` | 1.21.40 |
| `1.16.0` | 1.21.50 |
| `1.17.0` | 1.21.60 |

Tracks: **stable** (`2.10.0`), **beta** (`2.11.0-beta`, requires Beta APIs experiment), **internal**.

## Execution Privileges

| Mode | Where It Runs | What You Can Do |
| :--- | :--- | :--- |
| **Early execution** | Module top-level load, `system.beforeEvents.startup`, custom component/command registration | Configure startup state & registries only. World/player/entity mutation and most queries are forbidden. |
| **Restricted execution** *(formerly "read-only")* | `world.beforeEvents.*`, custom command callbacks, property getters | Read world state, cancel events (`ev.cancel = true`), call privileged APIs like `world.sendMessage()`. **Cannot** mutate world state (spawn entities, set blocks, set gamemode). Defer mutations via `system.run()`. |
| **Default execution** | `world.afterEvents.*`, `system.run*` callbacks, `system.runJob` coroutines | Full API surface available. |

## Promise Flushing in V2

In V1, promises resolved only once at the end of the tick. In V2, promises flush **continuously**:
- Resolve V2 promises
- Run system tasks → resolve V2 promises after each task
- Run after events → resolve V2 promises after each event type
- Promises also flush once during early execution (allowing async imports).
- **New in V2**: `await system.waitTicks(0)` is now valid and resolves in the **current tick**!

## Key Breaking Changes (V1 → V2)

- **`Entity.applyKnockback(horizontalForce: VectorXZ, verticalStrength: number)`**: Replaces separate `directionX, directionZ, horizontalStrength, verticalStrength`. Multiply normalized direction by old horizontal strength!
- **`Dimension.runCommandAsync` removed**: Use `system.runJob` for spreading expensive work across ticks.
- **`isValid` is a read-only property** (was `isValid()` method).
- **Invalid Entity throws**: `getComponents`, `getComponent`, `hasComponent`, `EntityComponent.getEntity`, and `EntityInventoryComponent.container` now **throw** if the entity is invalid instead of returning `undefined`.
- **Namespaces always included**: `EffectType.getName()` and `Effect.typeId` always return `minecraft:` prefix.
- **`minecraft:air` item removed** (still valid as a block!).
