## 2026-03-27 - [PData usage in hot paths]
**Learning:** Found that the codebase frequently uses `GetPData` (synchronous SQL queries) in hot paths like `PlayerSay` and periodic timers. This is a significant performance bottleneck in Garry's Mod.
**Action:** Implement in-memory caching for persistent player data that needs to be accessed frequently.
