# Indeks Panduan & Sample Resmi Mojang

Semua link resmi yang dibaca dan dipelajari:

## 1. Dokumentasi Resmi (`MicrosoftDocs/minecraft-creator`)
- Repo: https://github.com/MicrosoftDocs/minecraft-creator
- Web: https://learn.microsoft.com/en-us/minecraft/creator/
- Update notes: `Update1.26.0.md` s/d `Update1.26.50.md`
- Scripting: `v2-overview.md`, `versioning.md`, `execution-privilege.md`, `custom-components.md`, `custom-commands.md`, `events.md`, `system-run-guide.md`, `intro-to-ddui.md`, `script-performance.md`, `common-errors.md`
- Add-Ons: `GettingStarted.md`, `BehaviorPack.md`, `ResourcePack.md`, `AddonDevelopmentWorkflow.md`, `ComprehensivePackContents.md`, `MinecraftFileExtensions.md`, `ContentErrorLog.md`, `TroubleshootingAddons.md`, `MCToolsOverview.md`
- Blocks/Items/Entities: `AddCustomItems.md`, `intro-block-traits.md`, `multi-blocks.md`, `VoxelShapes.md`, `custom_projectiles.md`, `IntroductionToEntityProperties.md`
- Molang: `molang/introduction.md`, `molang/syntax-guide.md`, `molang/practical-molang.md`

## 2. Repo Sample Resmi Mojang & Microsoft (sudah dibaca kodenya)
- **[Mojang/bedrock-samples](https://github.com/Mojang/bedrock-samples)** — versi terbaru `1.26.70.3` (2026-12-08): 130 entity vanilla, `metadata/vanilladata_modules/`, dan `documentation/*.html`
- **[microsoft/minecraft-scripting-samples](https://github.com/microsoft/minecraft-scripting-samples)** — kode TypeScript asli untuk `custom-components`, `custom-commands`, `ts-starter-complete-cotta`, `howto-gallery`
- **[microsoft/minecraft-samples](https://github.com/microsoft/minecraft-samples)** — `custom_dimensions`, `custom_projectiles`, `multi-block_sample`, `culled_block_sample`
- **[Mojang/minecraft-creator-tools](https://github.com/Mojang/minecraft-creator-tools)** — CLI & web validator (`mctools.dev`)
- **[Mojang/minecraft-debugger](https://github.com/Mojang/minecraft-debugger)** — VS Code debugger (port `19144`)

## 3. Temuan Penting dari Membaca Kode Sample Asli
- Di `custom-commands/scripts/main.ts` dan `custom_dimensions/scripts/main.ts`, enum yang dipakai di kode asli adalah **`CommandPermissionLevel`** (bukan `CustomCommandPermissionLevel` seperti di sebagian artikel lama), `CustomCommandStatus.Success` / `Failure`, dan `CustomCommandParamType.Location`.
- `cheatsRequired: false` di `CustomCommand` memungkinkan slash command kustom dipakai **tanpa menghidupkan Cheats** (ramah achievement).
- `event.dimensionRegistry.registerCustomDimension(id)` dipanggil di dalam `system.beforeEvents.startup`.
- Untuk menaruh blok/struktur di dimensi baru, sample resmi memakai `await world.tickingAreaManager.createTickingArea(...)` lalu `removeTickingArea(id)` setelah selesai.
- Di `custom-components/scripts/CropGrowthComponent.ts`, block state dibaca/diubah lewat `perm.getState(...)` dan `block.setPermutation(perm.withState(...))`.
- Di `custom-components/scripts/SprayerComponents.ts`, partikel terarah memakai `MolangVariableMap.setVector3("direction", ...)` dan `@minecraft/math` (`Vector3Utils`).
- Di `ts-starter-complete-cotta/package.json`, toolchain resmi Microsoft memakai `@minecraft/core-build-tasks`, `eslint-plugin-minecraft-linting`, `@minecraft/vanilla-data`, `@minecraft/math`, dan `just-scripts`.
- Dari `mcbemodelingmasterAI`: rotasi JSON `[rx, ry, rz]` diterapkan sebagai right-handed `(-rx, ry, -rz)`, animasi ditambahkan ke bind pose, dan model digambar **mirror di sumbu X** (`east` di sisi low-x, `west` di sisi high-x).
- Dari `rayvin04/mc-bedrock-addon-creator`: untuk add-on ramah achievement, sertakan `"metadata": { "product_type": "addon" }` di manifest BP & RP, jangan pakai `-beta` atau experimental toggles, dan **jangan menimpa `player.json`** supaya kompatibel dengan add-on lain.
