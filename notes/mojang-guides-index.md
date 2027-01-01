# Indeks Panduan Resmi Mojang (MicrosoftDocs/minecraft-creator)

Semua catatan & skill kustom di repo ini disusun dari sumber resmi Mojang:
**Repo Sumber:** https://github.com/MicrosoftDocs/minecraft-creator
**Portal Web:** https://learn.microsoft.com/en-us/minecraft/creator/

## Core Add-Ons & Workflow
- `GettingStarted.md` — Pengenalan Add-On, instalasi di Windows/Android/iOS/Console
- `BehaviorPack.md` — Membuat Behavior Pack pertama
- `ResourcePack.md` — Membuat Resource Pack pertama
- `AddonDevelopmentWorkflow.md` — Workflow pengembangan, hot reload, Git, rilis
- `ComprehensivePackContents.md` — Daftar lengkap struktur folder BP, RP, Skin Pack
- `MinecraftFileExtensions.md` — `.mcaddon`, `.mcpack`, `.mcworld`, `.mcstructure`, `.mctemplate`, `.mcmeta`, `.mcproject`
- `BaseGameVersioning.md` — World template & base game versioning
- `TickJsonIntroduction.md` — Menjalankan function setiap tick via `tick.json`
- `ContentErrorLog.md` — Cara membaca & lokasi Content Log
- `TroubleshootingAddons.md` — Checklist debug bug JSON, entity, block, tekstur
- `MCToolsOverview.md` — Minecraft Creator Tools (`mctools.dev`) CLI & validator

## Blocks, Items, Entities & Worldgen
- `AddCustomItems.md` — Panduan lengkap membuat custom item (stack, icon, armor, trim, dyeable)
- `intro-block-traits.md` — Block traits (`placement_direction`, `placement_position`, `connection`, `multi_block`)
- `multi-blocks.md` — Multi-block data-driven (`parts` 2–4, vertikal 1.26.40+, horizontal 1.26.50+)
- `VoxelShapes.md` — AABB voxel shapes (`BP/shapes/`) untuk collision & face culling
- `custom_projectiles.md` — Custom projectiles (stabil di 1.26.30)
- `IntroductionToEntityProperties.md` — Entity properties (`int`, `float`, `bool`, `enum`, `client_sync`)
- `AddOns/CustomPackSettings.md` — Custom pack settings (+ multiselect 1.26.50)

## Molang
- `molang/introduction.md` — Konsep dasar Molang
- `molang/syntax-guide.md` — Operator, scopes (`t.`, `v.`, `c.`, `q.`), case-insensitivity, `return`
- `molang/practical-molang.md` — Pola Molang di JSON, animasi, render controller

## Script API v2.x (`creator/Documents/scripting/`)
- `v2-overview.md` — Perubahan besar V1 → V2, promise flushing, Custom Components V2
- `versioning.md` — Semver & tabel versi `@minecraft/server`
- `execution-privilege.md` — Early vs Restricted vs Default execution
- `custom-components.md` — Registrasi `BlockCustomComponent` / item component di `startup`
- `custom-commands.md` — Custom slash commands, enums, permission levels
- `events.md` — `WorldBeforeEvents`, `WorldAfterEvents`, `SystemBeforeEvents`, `SystemAfterEvents`
- `system-run-guide.md` — `system.run`, `runTimeout`, `runInterval`, `runJob`
- `intro-to-ddui.md` — Data-Driven UI (`CustomForm`, `MessageBox`, `Observable*`)
- `script-performance.md` — Profiling `.cpuprofile` di VS Code
- `common-errors.md` — Solusi error scripting yang paling sering terjadi

## Update Notes 1.26.x
- `Update1.26.0.md` — `1.26.0`
- `Update1.26.10.md` — `1.26.10` (Tiny Takeover, `@minecraft/server` v2.6.0)
- `Update1.26.20.md` — `1.26.20` (`@minecraft/server` v2.7.0, breaking tag format)
- `Update1.26.30.md` — `1.26.30` (`@minecraft/server` v2.8.0, `server-ui` v2.1.0, Custom Projectiles stabil)
- `Update1.26.40.md` — `1.26.40` (`@minecraft/server` v2.9.0, multi-block vertikal stabil, packaging archive)
- `Update1.26.50.md` — `1.26.50` (Wilderness Bound, `@minecraft/server` v2.10.0, `server-ui` v2.2.0, `server-graphics` v1.0.0, strict entity validation, multi-block horizontal & custom dimension JSON stabil)

## Repo Resmi Mojang / Microsoft Lainnya
- [Mojang/bedrock-samples](https://github.com/Mojang/bedrock-samples) — Vanilla BP/RP samples & JSON schemas
- [Mojang/minecraft-creator-tools](https://github.com/Mojang/minecraft-creator-tools) — CLI & web toolkit (`mctools.dev`)
- [Mojang/minecraft-debugger](https://github.com/Mojang/minecraft-debugger) — VS Code Script Debugger
- [microsoft/minecraft-scripting-samples](https://github.com/microsoft/minecraft-scripting-samples) — Sample Script API & GameTest
- [microsoft/minecraft-samples](https://github.com/microsoft/minecraft-samples) — Sample Add-Ons (items, multi-blocks, sounds, features)
