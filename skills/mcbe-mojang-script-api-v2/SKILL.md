---
name: mcbe-mojang-script-api-v2
description: >-
  Write, migrate, optimize, and debug Minecraft: Bedrock Edition Script API v2.x
  code in JavaScript or TypeScript (@minecraft/server v2.6–v2.10+, @minecraft/server-ui
  v2.1–v2.2+ including DDUI CustomForm/MessageBox/Observable, @minecraft/server-graphics
  v1.0.0, Custom Components V2, Custom Slash Commands, execution privileges, and
  system.run/runJob scheduling). Based directly on official Mojang docs up to 1.26.50.
---

# Minecraft Bedrock Script API v2.x (up to 1.26.50)

Use this skill whenever writing, upgrading from v1.x to v2.x, or debugging Bedrock
Behavior Pack scripts targeting `@minecraft/server` **2.x** (latest stable in 1.26.50:
`2.10.0`; `@minecraft/server-ui`: `2.2.0`; `@minecraft/server-graphics`: `1.0.0`).

## Golden Rules of Script API v2

1. **Respect Execution Privileges** (see [v2-architecture-and-privileges.md](./references/v2-architecture-and-privileges.md)):
   - **Early execution** (module top-level, `system.beforeEvents.startup`): register
     custom components & custom commands only; world/player APIs are NOT ready yet!
   - **Restricted execution** (`beforeEvents`, custom command callbacks): read-only
     gameplay state; defer mutations with `system.run(() => { ... })`.
   - **Default execution** (`afterEvents`, `system.run`, `system.runJob`): full API access.
2. **Always check `manifest.json` module versions**: Match semver to target Bedrock
   version (do NOT blindly pin beta unless intentionally using Beta APIs).
3. **Never assume `v1` idioms**: `runCommandAsync` is removed, `isValid` is now a
   read-only property, `applyKnockback` takes `VectorXZ` + vertical strength, and
   `getComponent` throws on invalid entities.
4. **Use Custom Components V2 flattened syntax**: Attach custom components directly in
   block/item `components` with optional parameters — no `minecraft:custom_components` wrapper.
5. **Prefer DDUI (`CustomForm`, `MessageBox`, `Observable*`)** when building reactive
   modern UIs in `@minecraft/server-ui`, or static `ActionFormData`/`ModalFormData`
   when targeting simple snapshots.

## Quick Minimal V2 Entrypoint (`BP/scripts/main.js`)

```javascript
import { system, world, CustomCommandPermissionLevel } from "@minecraft/server";

// Runs in EARLY execution privilege
system.beforeEvents.startup.subscribe((init) => {
  // 1. Register Custom Components V2
  init.blockComponentRegistry.registerCustomComponent("demo:bounce_pad", {
    onStepOn(ev) {
      ev.entity?.applyKnockback({ x: 0, z: 0 }, 0.8);
    },
  });

  // 2. Register Custom Slash Commands
  init.customCommandRegistry.registerCommand(
    {
      name: "demo:ping",
      description: "Replies pong to caller",
      permissionLevel: CustomCommandPermissionLevel.Any,
    },
    (origin) => {
      // Runs in RESTRICTED execution — defer world mutation via system.run!
      system.run(() => {
        origin.sourceEntity?.sendMessage("Pong!");
      });
      return { status: 0 };
    }
  );
});

// Runs in DEFAULT execution privilege
world.afterEvents.playerSpawn.subscribe(({ player, initialSpawn }) => {
  if (initialSpawn) {
    player.sendMessage("Welcome! Script API v2 ready.");
  }
});
```

## Reference Guides

- [V2 Architecture, Execution Privileges & Version Matrix](./references/v2-architecture-and-privileges.md)
- [Custom Components V2 & Custom Slash Commands](./references/custom-components-and-commands.md)
- [UI: Static server-ui & Reactive DDUI](./references/ui-and-ddui.md)
- [Tick Loop, system.run / runJob & Error Debugging](./references/system-scheduling-and-errors.md)
