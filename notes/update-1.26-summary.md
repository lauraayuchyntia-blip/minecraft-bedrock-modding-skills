# Ringkasan Update Minecraft Bedrock Creator 1.26.0 – 1.26.50

Disusun langsung dari `Update1.26.0.md` sampai `Update1.26.50.md` di `MicrosoftDocs/minecraft-creator`.

## 1.26.0
- Block geometry, collision box improvements, `connection` trait, Redstone Consumer, Liquid Detection, Connection Rule, Support, Leashable block component.
- Molang beta: `query.get_level_seed_based_fraction`.

## 1.26.10 (Tiny Takeover)
- **Stabil**: `@minecraft/server` **v2.6.0**.
- Camera splines & `attachToEntity` keluar dari experimental.
- Entity events baru stabil: `entityHeal`, `entityHurt` (before), `entityItemPickup`, `entityItemDrop`.
- Aim Assist API & `TickingAreaManager` stabil.
- `query.get_level_seed_based_fraction` stabil.
- Beta: pengenalan awal DDUI (`CustomForm`, `MessageBox`, `Observable`).

## 1.26.20
- **Stabil**: `@minecraft/server` **v2.7.0**, `@minecraft/common` **v1.3.0**.
- **Breaking**: format definisi **tags** modern wajib dipakai.
- Error di Content Log sekarang menampilkan **nama pack**.
- `Entity.addItem`, `BiomeTypes.get/getAll`, `BiomeType.hasTags/getTags`, `ClientSystemInfo.locale`.
- `minecraft:atmosphere_settings` format `1.26.20`.

## 1.26.30
- **Stabil**: `@minecraft/server` **v2.8.0**, `@minecraft/server-ui` **v2.1.0**.
- **Custom Projectiles** keluar dari experimental.
- Voxel Shapes `culling_shape`, Snow Logging, dan Sixteen-Way Rotation trait dirilis.
- Biome components `minecraft:surface_builder` & `minecraft:subsurface_builder` stabil (`noise_gradient` range `[-1, 1]`).

## 1.26.40
- **Stabil**: `@minecraft/server` **v2.9.0**.
- **Packaging**: pack files dikompresi dalam archive (raw duplicate dihapus).
- **Multi-block** vertikal (`minecraft:multi_block`) keluar dari experimental + fitur `minecraft:multi_block_feature`.
- API stabil baru: `Block.getParts`, `Dimension.calculateClosestBiomeFromSeed`, `EffectTypes.getAll`, `PlayerStart/CancelBreakingBlockAfterEvent`, `SoundInstance.stop`.
- `Dimension.fillBlocks` lebih cepat & fix filter.

## 1.26.50 (Wilderness Bound)
- **Stabil**: `@minecraft/server` **v2.10.0**, `@minecraft/server-ui` **v2.2.0**, `@minecraft/server-graphics` **v1.0.0**.
- **Beta**: `@minecraft/server` v2.11.0-beta, `@minecraft/server-ui` v2.3.0-beta, `@minecraft/server-admin`.
- **Multi-block horizontal** stabil + larangan `minecraft:block_entity` dicabut (tiap part punya block entity sendiri).
- **Custom dimension JSON** stabil (`minecraft:default_biome` khusus custom dimension; tinggi `-512..512` dengan toggle experimental).
- **`minecraft:sound`** block component stabil.
- **Strict Entity JSON validation** untuk `format_version >= 1.26.50` (lihat detail di `skills/mcbe-mojang-addons-1-26/references/blocks-items-entities.md`).
- Molang baru: `query.has_all_biome_tags`, `query.has_any_biome_tags`, `query.head_is_in_water`, `query.is_pack_setting_selected`.
- Pack settings **multiselect** baru.
- Sound APIs stabil: `SoundDurationInfo`, `World.soundDefinitionRegistry`.
- Block/Volume/Camera APIs stabil: `Dimension.cloneBlocks`, `Camera.addShake/stopShaking`, `Player.fogSettings`, `BlockDynamicPropertiesComponent`.
- Dedicated Server: **NetherNet** menjadi transport default.
