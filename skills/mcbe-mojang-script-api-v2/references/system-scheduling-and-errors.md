# Tick Loop, system.run / runJob & Error Debugging

Source: Official Mojang docs (`scripting/system-run-guide.md`, `scripting/common-errors.md`, `scripting/script-performance.md`).

## Scheduling APIs (No Infinite Loops!)

| API | Behavior |
| :--- | :--- |
| `system.run(cb)` | Runs once as soon as safe (next tick if called inside a `system.run` callback, preventing infinite recursion/watchdog shutdown). Use inside `beforeEvents` to defer world mutations. |
| `system.runTimeout(cb, ticks)` | Runs after `ticks`. `0` = ASAP this tick (be careful: can recurse!). `1` = same safety semantics as `system.run`. |
| `system.runInterval(cb, ticks)` | Repeats every `ticks` until `system.clearRun(id)`. |
| `system.runJob(generator)` | Cooperative coroutine across multiple ticks (replaces old `runCommandAsync` patterns for heavy work). |
| `await system.waitTicks(n)` | Promise wait. In Script API V2, `waitTicks(0)` works! |

## Watchdog & Performance

- Keep heavy loops inside `system.runJob(function* () { ... yield; })` so Bedrock's scripting watchdog doesn't terminate your script.
- Profile scripts with VS Code by opening the generated `.cpuprofile` files from `%APPDATA%\Minecraft Bedrock\logs\` (1.21.120+).

## Common Script Errors & Fixes

| Error | Cause & Fix |
| :--- | :--- |
| `Script threw an exception: Cannot read property ... of undefined` | Null-check entities/locations/components (`player?.location`). In V2, check `entity.isValid` (property, not method!). |
| `Module not found` | Missing/mismatched `dependencies` entry in `BP/manifest.json` (`module_name`, exact `version`). |
| `Read-only property` | Do not mutate `player.location.x = 100`; call `player.teleport({ x: 100, y, z })`. |
| `Restricted execution` error | Calling world-mutating APIs directly inside `beforeEvents` or custom command callbacks — wrap mutation in `system.run(() => { ... })`. |
| Debugger won't connect | Ensure VS Code is listening on port `19144`, firewall allows it, and `sourceMapRoot` / `generatedSourceRoot` match compiled TS. |
| Changes not taking effect | Check Content Log for load/syntax errors; verify you reloaded world/pack and bumped version when deploying. |
