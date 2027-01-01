# Custom Components V2 & Custom Slash Commands

Source: Official Mojang docs (`scripting/custom-components.md`, `scripting/custom-commands.md`, `scripting/v2-overview.md`).

## Custom Components V2

In V2, custom components are **flattened** directly inside block/item `components` (no `minecraft:custom_components` wrapper) and support **parameters** from JSON.

### Script Registration (inside `system.beforeEvents.startup`)

```typescript
import { BlockComponentStepOnEvent, BlockCustomComponent, BlockPermutation, system } from "@minecraft/server";

class TurnToAirComponent implements BlockCustomComponent {
  constructor() {
    this.onStepOn = this.onStepOn.bind(this);
  }
  onStepOn(e: BlockComponentStepOnEvent): void {
    e.block.setPermutation(BlockPermutation.resolve("minecraft:air"));
  }
}

system.beforeEvents.startup.subscribe((initEvent) => {
  initEvent.blockComponentRegistry.registerCustomComponent(
    "content:turn_to_air",
    new TurnToAirComponent()
  );
});
```

> Custom component callbacks are **stateless** — always use the event argument (`e.block`, `e.entity`, etc.) to identify the target instance.

## Custom Slash Commands

Register inside `system.beforeEvents.startup` via `init.customCommandRegistry`.

### Permission Levels (`CustomCommandPermissionLevel`)

| Level | Allowed Callers |
| :--- | :--- |
| `Any` | Any player or environment. |
| `GameDirectors` | Players with Operator Commands permission + command blocks / scripts. |
| `Admin` | Players with Operator Commands permission (blocked in automation/command blocks/scripts). |
| `Host` | Game host owner only. |
| `Owner` | Dedicated server console only. |

### Parameter Types (`CustomCommandParamType`)

| Param Type | JS/TS Value Type |
| :--- | :--- |
| `BlockType` | `BlockType` |
| `Boolean` | `boolean` |
| `EntitySelector` | `Entity[]` |
| `Float` | `number` |
| `Integer` | `number` |
| `ItemType` | `ItemType` |
| `Position` | `Vector3` |
| `PlayerSelector` | `Player[]` |
| `String` | `string` |
| `Enum` | Registered via `registerEnum(namespacedName, values[])` |

### Example with Enum & Deferred Execution

```typescript
import {
  CustomCommand,
  CustomCommandParamType,
  CustomCommandPermissionLevel,
  StartupEvent,
  system,
  world,
} from "@minecraft/server";

system.beforeEvents.startup.subscribe((init: StartupEvent) => {
  const registry = init.customCommandRegistry;
  registry.registerEnum("creator:mode", ["fast", "normal", "slow"]);

  const cmd: CustomCommand = {
    name: "creator:announce",
    description: "Broadcasts an announcement",
    permissionLevel: CustomCommandPermissionLevel.Admin,
    mandatoryParameters: [{ type: CustomCommandParamType.Enum, name: "creator:mode" }],
    optionalParameters: [{ type: CustomCommandParamType.Integer, name: "size" }],
  };

  registry.registerCommand(cmd, (_origin, mode, size) => {
    // Runs in restricted execution — ALWAYS wrap world mutations in system.run()!
    system.run(() => {
      world.sendMessage(`Mode: ${mode}, Size: ${size ?? 1}`);
    });
    return { status: 0 };
  });
});
```
