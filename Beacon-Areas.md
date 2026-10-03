**English** | [简体中文](信标区域)

# Beacon areas

Open an active beacon's interface to configure its chunk-loading and spawn-prevention controls, then click **Apply Settings**.

- Enable chunk loading and choose a radius within the beacon-level limit. Radius 0 covers 1×1 chunks; radius 1 covers 3×3. The local value `-1` selects the current level's maximum.
- Set a separate spawn-prevention radius and target all entities, hostile entities, or passive entities.
- Leave interception codes empty to use global rules, or supply codes for specific spawn sources.
- Global lists allow or block selected entity IDs. Within an applicable protected area/target category, the allowlist is checked before the blocklist.
- Global and optional per-owner quotas count unique force-loaded chunks across dimensions.
- Offline settings control when an absent owner's beacon loses effects, chunk loading, or spawn prevention.
- Range rendering, quota information, and optional Jade details help inspect beacon coverage.

Interception codes: **A** natural, **B** conversion, **C** command, **D** egg/bucket/dispenser, **E** spawner, **F** summoned, **G** event/reinforcement, **H** breeding. Without local codes or an entity-specific global rule, the default interception is natural spawning.

Generated defaults use level radii `[0, 1, 2, 3]`, a global limit of **500 chunks**, and an offline timeout of **4320 minutes**. Per-player quotas are initially disabled. Timeout `0` is immediate; `-1` disables the timeout. Saved interception rules update immediately; loaded beacon radius, quota, and offline state may need a beacon update or world reload.
