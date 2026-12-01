---
bump: patch
section: Fixed
scope: ["skills/release/scripts/release-check.ts", "skills/release/SKILL.md", "scripts/fixtures/release-state-probe.mjs", "scripts/check.ts"]
---

Release publishing no longer fails in shells with `noclobber` set. The
commands `release` prints wrote the changelog entry into a temp file that
already existed, which such a shell refuses — so the release was never
published.
