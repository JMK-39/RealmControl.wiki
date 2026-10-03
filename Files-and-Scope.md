**English** | [简体中文](文件与生效范围)

# Files and application scope

| File under `config/kineticcore/` | Contents / application |
| --- | --- |
| `worldblock.json` | Block bans, fixed/weighted targets, chances, startup-only loaded-chunk switches |
| `worldblock.old.json` | Companion backup for world-block rules |
| `worldgen.toml` | Structure and biome rules; apply on world/server start |
| `beacon.toml` | Global beacon behavior, quotas, and offline rules |
| `teleport.toml` | Teleport mode, bypass, master switch, and denial message |

World data stores beacon chunk-loading state and one-time chunk rewrite markers. Teleport grants are player data. `/kt reload` reloads registered block, worldgen, and teleport configuration; it does not re-create an already running world's generation setup or replace a full restart for loaded-chunk mode.
