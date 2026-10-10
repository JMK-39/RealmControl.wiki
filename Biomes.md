**English** | [简体中文](群系生成)

# Biomes

The biome editor supports replacing a biome, replacing biomes matched by a tag, removing matching climate entries, and restricting a rule to one dimension or all dimensions.

**Back** sits at the top left of both the biome list and individual rule editor. The rule list and dimension/source/target fields keep their existing positions; header titles leave room for navigation.

- A source can be a biome ID or `#biome_tag`; a replacement uses a target biome ID.
- Rules can target a specific dimension, or `*` for all dimensions.
- Removal excludes the matching entries from biome selection rather than turning existing terrain into empty space.
- Implementation applies to **MultiNoiseBiomeSource** dimensions. It does not apply to every custom biome source or vanilla's distinct End biome source.
- If removal would eliminate every climate entry in a dimension, that result is rejected instead of leaving an empty biome source.

Save biome rules and reload the world/restart the server. New generation uses the updated selection; already stored chunk biomes remain as generated.

For manual file editing, entries use `dimension|source|target`, for example `minecraft:overworld|minecraft:desert|minecraft:plains`. The target `null` means removal; the visual editor handles this format for you.
