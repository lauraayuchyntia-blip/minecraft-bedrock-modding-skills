---
name: bedrock-docs
description: Minecraft 基岩版（Bedrock Edition）开发文档知识库。当用户询问基岩版 addon/附加包、数据驱动（数据驱动开发）、行为包/资源包、脚本 API、Molang、方块/物品/实体/组件/事件、战利品表/配方/结构/生物群系/维度、命令/目标选择器/记分板、JSON UI、动画/渲染控制器/粒子/纹理/皮肤、服务端（Endstone/LeviLamina/Allay/Nukkit/BDS）、中国版模组 SDK（InnerCore/ICMod/ModPE）、BlockBench、存档/LevelDB、网络协议等问题时使用。基于基岩文档站点 miemiemethod.github.io/bedrock-docs。
---

# 基岩文档（bedrock-docs）

把「基岩文档」站点封装成可检索的知识源。AI 不靠记忆回答，而是**按索引定位页面 → 实时抓取正文 → 依据正文作答并附来源**。站点内容持续更新，抓取到的永远是最新版。

- 站点基址：`https://miemiemethod.github.io/bedrock-docs`
- 来源项目：Miemie Method 的社区托管文档（知识共享 CC BY-NC-SA 授权）

## 何时触发

用户问题涉及以下任一类，即启用本 skill：
- 数据驱动开发：自定义方块 / 物品 / 实体 / 生物群系 / 维度 / 地物(feature) / 结构 / 配方 / 战利品表 / 粒子 / 声音 / 纹理
- 脚本 API（TypeScript / @minecraft/script）、脚本自定义组件、事件监听、GameTest
- Molang（查询函数 / 数学函数）、动画、动画控制器、渲染控制器
- 清单(manifest)、行为包 / 资源包 / 皮肤包、本地化、JSON UI
- 命令、目标选择器、记分板、游戏规则、NBT、坐标
- 服务端：BDS、Endstone、LeviLamina、Allay、Nukkit-MOT / PocketMine、SerenityJS、RakNet、协议
- 中国版模组 SDK：InnerCore / ICMod、ModPE、ModAPI、Apollo 插件
- 工具：BlockBench、Chunky、Bridge、MC 创作者工具校验
- 存档 / LevelDB、网络协议包、地形生成、Shader

## 站点结构（先选对 section）

| Section | 前缀 | 定位 | 何时用它 |
|---|---|---|---|
| 参考 | `/refs/` | **API / 字段级参考**（组件、字段、参数、枚举、附表） | 问「这个字段/组件/API 的参数、取值、版本要求」 |
| 文档 | `/docs/` | **概念解释与说明** | 问「X 是什么、原理、怎么理解」 |
| 教程 | `/guides/` | **成体系的分步教程** | 问「怎么做 / 如何从头实现 Y」 |
| 翻译 | `/translations/` | 官方英文文档的**中文翻译**（bedrock-wiki、Endstone、LeviLamina、InnerCore、协议等） | 想要某官方资料的中文版 |
| 帮助 | `/help/` | 玩家 / 创作者使用帮助（账号、多人、编辑器、中国版发布） | 使用层面的操作问题 |
| 话题 | `/topics/` | 专题讨论（addon 性能、命令兼容性等） | 进阶 / 对比 / 性能话题 |
| 专栏 | `/blog/` | 开发者个人技术文章 | 一般不用，除非用户明确要 |

**选择原则**：要字段/参数 → `refs`；要概念 → `docs`；要步骤 → `guides`。注意 `docs` 与 `refs` 有大量同名 slug（如 `block`），含义不同，别混用。

## URL 规则

`<基址>/<路径>`，**路径以 `/` 结尾**。例：
- `https://miemiemethod.github.io/bedrock-docs/refs/addon/block-component/`
- `https://miemiemethod.github.io/bedrock-docs/guides/addons/data-driven/blocks/adding-custom-blocks/`

slug 一律小写英文短横线分隔。中文页用 URL 编码（见 index.md 的 blog 条目）。

## 工作流程

1. **判断 section**：按上表确定用 refs / docs / guides / translations。
2. **定位页面**：
   - 先查下方「高频页面速查表」——命中则直接得 slug。
   - 没命中 → 读取 `reference/index.md`，在对应 section 里按关键词找最匹配的 slug（可多读一次）。
   - 仍不确定 → 抓该 section 的目录页（如 `https://.../refs/addon/`、`.../guides/addons/`），看子页列表再定。
3. **抓取正文**：用 `visit_web` 访问目标 URL（见「抓取注意事项」）。
4. **作答**：依据抓到的正文组织答案；**必须附上来源 URL**；内容含版本号 / format_version / 实验特性要求时，原样保留并提醒用户。
5. **不够则续抓**：正文里提到的相关页可继续抓（一次最多补抓 1~2 页，避免过度抓取）。

## 高频页面速查表

### 参考 refs/addon（数据驱动核心）
- 方块定义 `refs/addon/block/` · 方块组件 `refs/addon/block-component/` · 方块状态 `refs/addon/block-state/` · 方块特质 `refs/addon/block-trait/` · 体素形状 `refs/addon/voxel-shape/`
- 物品定义 `refs/addon/item/` · 物品组件 `refs/addon/item-component/`
- 实体 `refs/addon/entity/` · 实体组件 `refs/addon/entity-component/` · 实体事件 `refs/addon/entity-event/` · 实体AI目标 `refs/addon/entity-ai-goal/` · 实体过滤器 `refs/addon/entity-filter/`
- Molang 数学 `refs/addon/molang-math-function/` · Molang 查询 `refs/addon/molang-query-function/`
- 生物群系 `refs/addon/biome/` · 客户端生物群系 `refs/addon/client-biome/` · 维度 `refs/addon/dimension/` · 地物 `refs/addon/feature/` · 地物规则 `refs/addon/feature-rule/`
- 拼图结构 `refs/addon/jigsaw-structure/` · 模板池 `refs/addon/jigsaw-template-pool/` · 处理器列表 `refs/addon/jigsaw-processor-list/` · 结构集 `refs/addon/jigsaw-structure-set/`
- 战利品表 `refs/addon/loot-table/` · 交易表 `refs/addon/trade-table/` · 配方 `refs/addon/recipe/` · 生成规则 `refs/addon/spawn-rule/`
- 粒子 `refs/addon/particle/` · 几何体 `refs/addon/geometry/` · 动画 `refs/addon/animation/` · 动画控制器 `refs/addon/animation-controller/` · 渲染控制器 `refs/addon/render-controller/` · 纹理集 `refs/addon/texture-set/`
- 清单 schema `refs/addon/manifest-schema/` · 清单 header `refs/addon/manifest-header/` · 清单 module `refs/addon/manifest-module/`
- 对话 `refs/addon/dialogue-document/` · JSON UI `refs/addon/json-ui/` · 相机 `refs/addon/camera/`
- 渲染设置：光照 `refs/addon/lighting-settings/` · 大气 `refs/addon/atmosphere-settings/` · 色彩分级 `refs/addon/color-grading-settings/` · PBR `refs/addon/pbr-fallback-settings/` · 点光 `refs/addon/point-light-settings/` · 阴影 `refs/addon/shadow-settings/` · 水体 `refs/addon/water-settings/` · 迷雾 `refs/addon/fog-settings/` · 世界设置 `refs/addon/world-setting/`

### 参考 refs（命令 / 附表 / 服务端）
- 命令清单 `refs/commands/command-list/` · 命令参数类型 `refs/commands/command-argument-type/` · 选择器参数 `refs/commands/selector-parameter/` · 伤害原因 `refs/commands/damage-cause/`
- 附表：原版方块 `refs/tables/blocks/vanilla_blocks/` · 方块状态 `refs/tables/blocks/block_states/` · 方块形状 `refs/tables/blocks/block_shapes/` · 原版物品 `refs/tables/items/vanilla_items/` · 原版实体 `refs/tables/entities/vanilla_entities/` · 原版生物群系 `refs/tables/biomes/vanilla_biomes/` · 原版粒子 `refs/tables/particles/vanilla_particles/`
- 服务端 API：Endstone `refs/server/endstone-api/` · LeviLamina `refs/server/levilamina-api/` · Allay `refs/server/allay-api/` · Serenity `refs/server/serenity-api/` · Nukkit-MOT `refs/server/nukkit-mot-api/` · BDS server.properties `refs/server/bds-server-properties/` · 协议变更 `refs/server/bedrock-protocol-changelog/` · 服务端生态 `refs/server/server-software-ecosystem/`
- 中国版模组 SDK：总览 `refs/modsdk/china-api-reference-overview/` · 目录 `refs/modsdk/china-api-reference-archive/` · ModAPI 通用 `refs/modsdk/modapi-common-api/` · 实体 `refs/modsdk/modapi-entity-api/` · 玩家 `refs/modsdk/modapi-player-api/` · 方块与世界 `refs/modsdk/modapi-block-api/` · 事件索引 `refs/modsdk/modapi-event-index/`

### 文档 docs（概念）
- 总览 `docs/` · 数据驱动 `docs/general/data-driven/` · 版本 `docs/general/version/` · 格式版本 `docs/general/format-version/`
- 方块 `docs/general/block/` · 方块实体 `docs/general/block-entity/` · 方块状态 `docs/general/block-state/` · 物品 `docs/general/item/` · 实体 `docs/general/entity/` · 组件 `docs/general/component/` · 事件 `docs/general/event/`
- NBT `docs/general/nbt/` · Molang `docs/general/molang/` · 命令 `docs/general/command/` · 命令方块 `docs/general/command-block/` · 记分板 `docs/general/scoreboard/` · 目标选择器 `docs/general/target-selector/` · 游戏规则 `docs/general/game-rule/` · 结构 `docs/general/structure/`
- 生物群系 `docs/general/biome/` · 维度 `docs/general/dimension/` · 区块 `docs/general/chunk/` · 地形生成 `docs/general/terrain-generation/` · 坐标 `docs/general/coordinate/` · 状态效果 `docs/general/status-effect/` · 附魔 `docs/general/enchantment/` · 投射物 `docs/general/projectile/` · 红石 `docs/general/redstone/` · tick `docs/general/tick/` · 随机刻 `docs/general/random-tick/` · JSON `docs/general/json/` · JSON UI `docs/general/json-ui/`
- 附加包 `docs/addon/addon/` · 行为包 `docs/addon/behavior-pack/` · 资源包 `docs/addon/resource-pack/` · 清单 `docs/addon/manifest/` · 本地化 `docs/addon/localization/` · 纹理 `docs/addon/texture/` · 声音 `docs/addon/sound/` · 皮肤包 `docs/addon/skin-pack/` · 脚本API `docs/addon/script-api/`
- 客户端：ModPE `docs/client/modpe/` · Horizon `docs/client/horizon/` · InnerCore `docs/client/innercore/` · LeviLamina客户端 `docs/client/levilamina-client/`
- 服务端：Allay `docs/server/allay/` · BDS `docs/server/bds/` · Endstone `docs/server/endstone/` · LeviLamina `docs/server/levilamina/` · Nukkit-MOT `docs/server/nukkit-mot/` · PocketMine-MP `docs/server/pocketmine-mp/` · 插件 `docs/server/plugin/` · 插件加载器 `docs/server/plugin-loader/` · 协议 `docs/server/protocol/` · RakNet `docs/server/raknet/` · Serenity `docs/server/serenity/`
- 存档 `docs/save/save/`

### 教程 guides
- 总览 `guides/addons/` · 理解附加包 `guides/addons/understanding-addons/` · 开发工作流 `guides/addons/addon-development-workflow/` · 排查问题 `guides/addons/troubleshooting/`
- 数据驱动总览 `guides/addons/data-driven/` · 自定义方块 `guides/addons/data-driven/blocks/adding-custom-blocks/` · 自定义实体 `guides/addons/data-driven/entities/adding-custom-entities/` · 自定义物品 `guides/addons/data-driven/items/adding-custom-items/`
- 脚本API `guides/addons/script-api/` · 第一个脚本 `guides/addons/script-api/building-your-first-scripts/` · 自定义命令 `guides/addons/script-api/custom-commands/` · GameTest `guides/addons/script-api/game-tests/`
- JSON UI `guides/addons/json-ui/`
- 入门：中国版 `guides/china-getting-started/` · 国际版 `guides/international-getting-started/` · 中国版联机 `guides/china-network-games/`
- 服务器：Allay `guides/servers/allay/` · Endstone `guides/servers/endstone/` · LeviLamina `guides/servers/levilamina/` · Nukkit/PocketMine `guides/servers/nukkit-pocketmine/` · Serenity `guides/servers/serenity/` · BDS `guides/servers/bds/`
- 工具：BlockBench `guides/tools/blockbench/` · Chunky `guides/tools/chunky/` · Bridge `guides/tools/bridge/` · 编辑器 `guides/tools/editor/` · JSON Schemas `guides/tools/json-schemas/`
- Shader `guides/shaders/` · 社区模组 `guides/community-mods/`（InnerCore `guides/community-mods/icmod/` · ModPE `guides/community-mods/modpe/`）· VR `guides/vr/`

### 翻译 / 帮助 / 话题
- 翻译入口 `translations/` · bedrock-wiki 中文 `translations/bedrock-wiki/` · Endstone 中文 `translations/endstone/` · LeviLamina 中文 `translations/levilamina/` · InnerCore 中文 `translations/innercore/` · 协议中文 `translations/protocol/` · 帮助中心变更日志 `translations/help-center/changelogs/`
- 帮助 `help/` · Minecraft 使用 `help/minecraft/`（账号与多人 `help/minecraft/account-sign-in-and-multiplayer/`、实验特性 `help/minecraft/enabling-experimental-features/`、启动编辑器 `help/minecraft/launching-editor/`、内容导入 `help/minecraft/importing-and-activating-content/`、中国版FAQ `help/minecraft/china-faq/`、中国版发布 `help/minecraft/china-publishing-guide/`）
- 话题：addon 性能 `topics/addon-performance/` · 命令兼容性 `topics/command-compatibility/`

**完整清单**：以上未覆盖的页面，读取 `reference/index.md`（按 section 分组的全部 slug + 中文标题）。

## 抓取注意事项

- 用 `visit_web` 访问页面 URL。返回里 **`Results:` 是导航链接列表（不是正文）**，**`Content:` 才是正文**，从第一个标题开始。
- 若正文很长，`visit_web` 会自动存到缓存文件并返回 `Full content saved to file: <路径>`；此时用 `read_file` / `read_file_part`（environment 默认 android）读取该文件。
- 页面里的 Cookie 横幅、侧边栏目录属噪音，忽略即可。
- 抓取失败或 404 → slug 拼错了，回 index.md 核对；仍不行则抓 section 目录页看真实子页。

## 约束与边界

- **只读**：只抓取与阅读，不登录、不提交、不改站点。
- **以抓取正文为准**，不要用记忆补全字段/版本；站点标注了 `format_version` / 实验特性（Upcoming Creator Features / Beta API）/ 版本号的，答案里必须保留并提示。
- 中文内容优先用本站点（已是中文）；`translations/` 下是官方英文文档的翻译，措辞可能与中文原创页不同。
- 不确定某页是否存在时，先抓 section 目录页验证，别凭空给 URL。
- 控制抓取次数：一次回答通常 1~3 页足够；避免为凑全而批量抓取整站。

## 期望输出

1. 直接回答用户问题（用抓到的正文内容）。
2. 涉及具体字段/参数时给出准确取值与版本/实验要求。
3. **文末附来源**：`来源：<页面标题> — <完整 URL>`（多页则列多条）。

## 资源

- `reference/index.md` — 全站页面完整索引（按 section 分组的 slug + 中文标题 + 完整 URL 规则）。
- `reference/examples.md` — 一次真实的定位→抓取→作答示例。
