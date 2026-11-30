---
bump: patch
section: Fixed
scope: ["skills/config/scripts/roster-check.ts", "scripts/check.ts"]
---

Model planning no longer crashes with "basename is not defined" when the
agent roster holds roles declaring `job:` — the case for every roster
migrated by the 0.10.0 upgrade.
