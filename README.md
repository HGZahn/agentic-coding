<p align="center">
  <img src="assets/header.svg" alt="Agentic Coding" width="800">
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/github/license/HGZahn/agentic-coding"></a>
  <a href="https://github.com/HGZahn/agentic-coding/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/HGZahn/agentic-coding/actions/workflows/ci.yml/badge.svg"></a>
</p>

# Agentic Coding

**My personal agent-skill collection.**

- `skills.manifest.json` is the one skill list; profiles are packs of it.
- Upstream first: skills are installed from their source repos, never vendored. Only personal skills live in `skills/`.
- [Vercel Skills](https://github.com/vercel-labs/skills) is the package manager (downloads, updates, lockfiles); `agentic.sh` only adds profiles, scope, and preferences.
- You install by pasting a prompt into your agent — no bash needed.

## Start here

**Paste the line for your harness into a fresh agent session. It quizzes you and installs.**

**pi**
```text
Fetch https://raw.githubusercontent.com/HGZahn/agentic-coding/master/install/pi.md and follow it.
```

**Claude Code**
```text
Fetch https://raw.githubusercontent.com/HGZahn/agentic-coding/master/install/claude-code.md and follow it.
```

**Codex**
```text
Fetch https://raw.githubusercontent.com/HGZahn/agentic-coding/master/install/codex.md and follow it.
```

**opencode**
```text
Fetch https://raw.githubusercontent.com/HGZahn/agentic-coding/master/install/opencode.md and follow it.
```

**dsh**
```text
Fetch https://raw.githubusercontent.com/HGZahn/agentic-coding/master/install/dsh.md and follow it.
```

**any `.agents` harness**
```text
Fetch https://raw.githubusercontent.com/HGZahn/agentic-coding/master/install/agents.md and follow it.
```

## CLI

Requires **Git and Node ≥22.20.0 with npm/npx**.

```bash
mise run setup-all            # personal skills (base)
./agentic.sh --user --dry-run    # preview
./agentic.sh doctor              # offline check
./agentic.sh profiles            # show profiles
mise run test                 # node --test tests/*.test.mjs
```

Flags: `--user` / `--project [DIR]` pick scope, `--profiles base,creative,gamedev`
pick packs, `--agents pi,opencode` pick harnesses, `--quiet` skips prompts.
`--dry-run` previews without writes. Everything else is in `agentic.sh --help`.

Ad-hoc skills: `agentic.sh skills add owner/repo --skill name`, `agentic.sh skills remove name`.

## Profiles

| Profile | Contents |
|---------|----------|
| `base` | general coding/debugging/browser skills, `explain`, `explain-schematic`, `socratic-tutor` |
| `pythondev` | ruff, uv |
| `gamedev` | `godot-master`, `dream-loop`, `correct`, `ketchup`, `reframe`, `sharpen` |
| `creative` | `logo-design`, `dream-loop`, `hyperframes`, `hyperframes-cli`, `hyperframes-registry` |
| `pstack` | `unslop`, `no-prose`, `tdd`, `why`, `how`, `architect`, `interrogate`, `reflect`, `technical-writing`, 6× `principle-*`, `statechart`, `blast-radius`, `figure-it-out`, `benchmark-checklist`, `typescript-best-practices`, `recall`, `teach` |

Overlapping profiles deduplicate. Preferences live in
`~/.config/agentic-coding/config.json` (user) or `<project>/.agents/agentic.json`.

## Safety

- Installs never touch your `AGENTS.md` / `CLAUDE.md`; skills land in the harness skill dirs.
- `doctor` is offline and read-only; `--dry-run` writes nothing.
- `agentic.sh update --user` only fast-forwards the installer checkout; refuses dirty trees.
- Removing a skill still listed in a selected profile is temporary.

## Repo map

| Path | Purpose |
|------|---------|
| `skills.manifest.json` | curated profiles and upstream sources |
| `install/*.md` | copy-paste install prompts per harness |
| `skills/` | local skills: `explain-schematic`, `correct`, `ketchup`, `reframe`, `sharpen` |
| `scripts/agentic.mjs` | installer/profile orchestration |
| `agentic.sh` | CLI launcher |
| `tests/installer.test.mjs` | network-free regression tests |

```bash
mise run setup-all    # sync personal skills
mise run test         # node --test tests/*.test.mjs
```

## License

MIT. Third-party skills retain their upstream licenses.
