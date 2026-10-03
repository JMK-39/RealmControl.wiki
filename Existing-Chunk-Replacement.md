**English** | [简体中文](旧区块一次性替换)

# Optional one-time replacement in existing chunks

Fixed and weighted replacement each have their own **Loaded Chunks** switch. Both default to off.

- Enabling either switch takes effect only after a **full game/server process restart**. Saving or `/kt reload` cannot register or unregister this feature live.
- When enabled at startup, old chunks are queued when they load and processed at most **one chunk per tick**.
- Each chunk is marked after processing, separately for fixed and weighted replacement. Changing rules does not automatically rescan chunks already completed for that rule type.
- The operation uses block contents, not a record of whether a block was placed by a player. Matching blocks in existing builds can therefore also change.
- This feature does not regenerate structures or replace stored biomes in existing terrain.

Use this switch when existing terrain should be migrated, and review source rules against the world before enabling it. With both switches off at startup, the chunk-scanning handlers and processing queue are not installed.
