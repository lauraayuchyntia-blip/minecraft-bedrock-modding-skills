# Troubleshooting, Content Log & MCTools

Source: Official Mojang docs (`ContentErrorLog.md`, `TroubleshootingAddons.md`, `MCToolsOverview.md`, `AddonDevelopmentWorkflow.md`).

## Enable Content Log First

Never debug Bedrock JSON blindly:
1. Settings → **Creator** → enable **Content Log File** and **Content Log GUI**.
2. Watch for `[Error]`, `[Warning]`, `[Scripting][Error]` entries.
3. Since **1.26.20**, Error log lines include the **pack name** directly!
4. Windows 1.21.120+ log path: `%APPDATA%\Minecraft Bedrock\logs\`.

## Quick Bug Checklist

| Symptom | Most Likely Cause |
| :--- | :--- |
| Pack doesn't show up | Invalid `manifest.json` JSON syntax, duplicate UUIDs, or pack folder nested one extra level inside `.mcpack`. |
| Pink/black checkered texture | Wrong shortname in `item_texture.json` / `terrain_texture.json` / client entity, missing PNG, or typo in path (lowercase/no extension!). |
| Entity falls through world | Missing/invalid `minecraft:physics` or `minecraft:collision_box` (check 1.26.50 strict schema!). |
| Component group doesn't activate | Typo in event name or `component_groups` key, or entity `format_version` rejects malformed component silently. |
| Block doesn't drop loot | Missing/wrong `minecraft:loot` table path or block mineable/destructible config. |
| Entity JSON fails in 1.26.50+ | Check `minecraft:interact` arrays, `minecraft:projectile` `anchor`/`damage`/`spawn_chance`, and `ranged_attack.attack_range`. |
| Script changes ignored | World not reloaded, pack version not incremented when updating deployed pack, or syntax error killed script module at startup. |

## Official Mojang Tooling

- **Minecraft Creator Tools (`mctools.dev`)**: [Mojang/minecraft-creator-tools](https://github.com/Mojang/minecraft-creator-tools) — web UI, CLI validator, pack analyzer, starter templates, MCP/AI workflows.
- **Vanilla Samples & Schemas**: [Mojang/bedrock-samples](https://github.com/Mojang/bedrock-samples) (`main` = latest release, `preview` = beta/preview).
- **Script Samples**: [microsoft/minecraft-scripting-samples](https://github.com/microsoft/minecraft-scripting-samples) and [microsoft/minecraft-samples](https://github.com/microsoft/minecraft-samples).
- **VS Code Debugger**: [Mojang/minecraft-debugger](https://github.com/Mojang/minecraft-debugger) (default debug port `19144`).
