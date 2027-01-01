# Ringkasan Update Minecraft Bedrock Creator 1.26.0 – 1.26.50 (+ bedrock-samples 1.26.70.3)

Sumber: `MicrosoftDocs/minecraft-creator` (`Update1.26.0.md` – `Update1.26.50.md`) dan `Mojang/bedrock-samples/main/version.json`.

- **1.26.10**: `@minecraft/server` **v2.6.0** stabil; camera splines & `attachToEntity`; event `entityHeal`, `entityHurt` (before), `entityItemPickup`, `entityItemDrop`; Aim Assist; `TickingAreaManager`; `query.get_level_seed_based_fraction`.
- **1.26.20**: `@minecraft/server` **v2.7.0** stabil; breaking tag format modern; nama pack muncul di baris `[Error]` Content Log; `BiomeTypes`, `Entity.addItem`, `ClientSystemInfo.locale`.
- **1.26.30**: `@minecraft/server` **v2.8.0** & `@minecraft/server-ui` **v2.1.0** stabil; Custom Projectiles keluar experimental; Voxel Shapes `culling_shape`, Snow Logging, Sixteen-Way Rotation trait.
- **1.26.40**: `@minecraft/server` **v2.9.0** stabil; packaging archive; multi-block vertikal stabil; `Block.getParts`, `Dimension.calculateClosestBiomeFromSeed`, `EffectTypes.getAll`.
- **1.26.50**: `@minecraft/server` **v2.10.0**, `@minecraft/server-ui` **v2.2.0**, `@minecraft/server-graphics` **v1.0.0** stabil; multi-block horizontal stabil + block entity di tiap part; custom dimension JSON stabil (`minecraft:default_biome`); `minecraft:sound` block component stabil; **strict entity JSON validation** untuk `format_version >= 1.26.50`; Molang `query.has_all_biome_tags`, `query.has_any_biome_tags`, `query.head_is_in_water`, `query.is_pack_setting_selected`; NetherNet default di BDS.
- **1.26.70.3** (`bedrock-samples` terbaru, 2026-12-08): 1.26.60 & 1.26.70 tersedia di changelog resmi Feedback Minecraft dan sample vanilla `Mojang/bedrock-samples`.
