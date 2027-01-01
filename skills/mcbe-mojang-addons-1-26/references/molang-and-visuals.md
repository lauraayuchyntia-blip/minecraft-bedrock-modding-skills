# Molang, Animations & Render Controllers

Source: Official Mojang docs (`molang/syntax-guide.md`, `molang/practical-molang.md`, `Update1.26.0.md`–`Update1.26.50.md`).

## Molang Core Syntax

- **Case-insensitive**, except string literals (which preserve case).
- Single expression: omit trailing semicolon `math.sin(query.anim_time * 1.23)`.
- Multi-statement expression: end **every** statement with `;` and finish with `return <expr>;`. Omitting `return` returns `0.0`!

```text
temp.moo = math.sin(query.anim_time * 1.23);
temp.baa = math.cos(query.life_time + 2.0);
return temp.moo * temp.moo + temp.baa;
```

## Variable Scopes & Lifetimes

| Prefix | Lifetime | Access |
| :--- | :--- | :--- |
| `temp.` (`t.`) | Current evaluation scope only | Read/Write |
| `variable.` (`v.`) | Persists on the actor (per entity instance) | Read/Write |
| `context.` (`c.`) | Provided by game for current context (e.g. `c.item_slot`) | Read-only |
| `query.` (`q.`) | Engine state queries on actor/block/world | Read-only |
| `math.` | Built-in math helpers (`sin`, `cos`, `clamp`, `lerp`, `random`) | Function |

## Key Operators

- Logical: `!`, `||`, `&&`, `<`, `<=`, `>=`, `>`, `==`, `!=`
- Math: `*`, `/`, `+`, `-`
- Conditional: `cond ? a : b` (ternary), `cond ? a` (binary)
- Null coalescing: `??` (safe fallback for missing vars / stale actor refs)
- Resource refs: `geometry.<name>`, `texture.<name>`, `material.<name>`
- Experimental/advanced: `loop`, `for_each`, `break`, `continue`, `->` (arrow operator), `[]` (arrays)

## Notable 1.26.x Molang Queries

- `query.get_level_seed_based_fraction` — stable since 1.26.10 (world-seed deterministic fraction).
- `query.has_all_biome_tags` — added in 1.26.50 (worldgen: 1.0 if biome has all listed tags).
- `query.has_any_biome_tags` — added in 1.26.50 (worldgen: 1.0 if biome has any listed tag).
- `query.head_is_in_water` — added in 1.26.50 (true if entity head is submerged).
- `query.is_pack_setting_selected` — added in 1.26.50 (multiselect pack setting check).
- `query.block_state('custom:is_lit')` — read block states in permutations & rules.

## Resource Pack Overwrite vs Merge Rules

- **`RP/entity/*.json`**: **Overwrites** vanilla completely. Start from `Mojang/bedrock-samples` vanilla file when extending a vanilla mob or player.
- **`RP/animations/`, `RP/animation_controllers/`, `RP/render_controllers/`, `RP/models/entity/`, `RP/materials/`**: **Merge** with vanilla. Define only your namespaced files.

## Block Permutations Example (Molang condition)

```json
{
  "condition": "query.block_state('custom:is_lit') == true",
  "components": {
    "minecraft:light_emission": 15
  }
}
```

## Additional Community Resource

For deep RP visual patterns (ESP markers, halos, health-responsive render controllers, particle effects), see upstream reference [Mirgellty/MCBE-Resource-Pack-Skill](https://github.com/Mirgellty/MCBE-Resource-Pack-Skill) (referenced via link only — no license declared in upstream repo).
