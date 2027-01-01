# Minecraft Bedrock Modding Skills & Mojang Guide Notes

Kumpulan **Agent Skills (`SKILL.md`)** dan catatan resmi **Mojang / Microsoft** untuk
modding **Minecraft: Bedrock Edition** (Add-Ons BP/RP, JSON, Molang, Entity/Block/Item,
dan Script API v2.x hingga **1.26.50**).

Semua file dibuat & disimpan langsung di GitHub (tanpa memenuhi storage HP).

## Struktur Repository

```text
minecraft-bedrock-modding-skills/
├── README.md
├── UPSTREAM_SOURCES.md
├── skills/
│   ├── mcbe-mojang-addons-1-26/       # Skill resmi 1.26.x: BP/RP, Manifest, Blocks, Multi-Blocks, VoxelShapes, Items, Entities, Molang, Troubleshooting
│   ├── mcbe-mojang-script-api-v2/     # Skill resmi Script API v2.x: @minecraft/server v2.10.0, server-ui v2.2.0 / DDUI, Custom Components V2, Commands
│   ├── minecraft-bedrock-addon-dev/   # Upstream MIT (AIKUSAN): workflow cepat add-on, manifest & .mcpack/.mcaddon
│   └── mcbe-addon-localization/       # Upstream MIT (DEVILENMO): lokalisasi .lang, display_name, implicit keys, UI script
└── notes/
    ├── mojang-guides-index.md         # Indeks panduan resmi Mojang + link langsung
    └── update-1.26-summary.md         # Ringkasan update 1.26.0 -> 1.26.50 + breaking changes
```

## Cara Load Skill Ini (Antigravity / Claude Code / Codex / Cursor)

### Opsi 1: CLI `skills` (jika pakai PC / cloud workspace)
```bash
npx -y skills add lauraayuchyntia-blip/minecraft-bedrock-modding-skills
```

### Opsi 2: Antigravity `.agents/skills.json` (tanpa menyalin manual)
Arahkan ke folder `skills/` setelah checkout di repo proyekmu / cloud codespace:
```json
{
  "entries": [
    { "path": "path/to/minecraft-bedrock-modding-skills/skills" }
  ]
}
```

## Sumber Resmi & Lisensi
Lihat [UPSTREAM_SOURCES.md](./UPSTREAM_SOURCES.md) untuk atribusi lengkap dan lisensi MIT.
