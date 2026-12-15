# AGENTS.md (project: agentic-coding)

Curated agent-skill installer. **Skills only** — profiles map to upstream skill sources.

## This repo

- `skills.manifest.json` is the only skill list — profiles map to upstream sources.
- `install/*.md` hold the user-facing copy-paste install prompts (pi, claude-code, codex, opencode, dsh, agents). README links them via raw master URLs. Keep them short and hand-written; no generator.
- Skills fetched via `npx skills`, not vendored (except local `skills/` entries).
- `agentic.sh` auto-detects personal/project scope; `--user` and `--project [dir]` override it.
- `scripts/agentic.mjs` orchestrates profiles and preferences; Vercel Skills owns skill installation and updates. Do not build a second skill manager.
- Idempotent: `doctor` reports missing selected skills offline, `--dry-run` previews without writes/fetches.
- Edit the manifest → `mise run setup-all`.
- Verify with `node --test tests/*.test.mjs`; use temporary homes/projects, never live installs, when testing.
