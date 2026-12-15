---
name: explain-schematic
description: 'Explain something technical to Hannes (ADHD): one core sentence, then short headed sections with ASCII schematics (boxes and arrows, side-by-side tables, layer stacks, progress bars) and bullets. Use for "explain", "erklär mir", "what are we doing here", "what is X technically", "how far are we".'
---

# Explain with a schematic

Hannes understands technology best through pictures made of text: boxes with arrows,
side-by-side comparisons, bars. Long prose loses him. He praised this style on 2026-10-12
("das verstehe ich echt gut dadurch") and asked to keep it in every repo.

## Form

1. **One sentence first** that sums up the whole thing. No preamble.
2. **Small sections** with a heading, one idea each. Headings as questions or short claims
   ("What the generator does", "Where we stand").
3. **One ASCII schematic per section** when it shows a relation. Four base forms:
   - Pipeline: `[A] ──tool──▶ [B] ──tool──▶ [C]`
   - Side by side: two columns, left original, right result, line by line.
   - Layers: boxes stacked, arrow "calls" or "overrides" downwards.
   - Progress: phase, bar of █ and ░, status in two words.
4. **Bullets under the schematic** explain the boxes. First words bold, one or two sentences.
5. **Numbers only when they change something**, then in the schematic or a table, not in prose.
6. **Jargon translated on first use** in parentheses or in the bullet. No unexplained acronyms.
7. **Honest status**: done, running, "cheap work for later". Plain language, no gloss.
8. End without a closer. Last section is "What the open points mean" or "Next step".

## Reply rules

No intro, no closing phrase, max five bullets per list, restate state each time
(step X of Y), concrete time estimates, make wins visible.

## Example (this repo)

### What this repo does, in one sentence

`release:render` renders every Helm chart into plain YAML in Git; one Argo CD app per group
renders a Kustomize overlay and applies it to its namespace.

### Where a module's settings come from

```
  kubernetes/base/modules/values/mod-users.yaml     our values (memory, JVM, integrations)
                 │ tools/render-release.py (+ image tag, sidecar, pull secret)
                 ▼
  kubernetes/base/modules/rendered/mod-users.yaml   plain YAML, never edited by hand
                 │ patched by
                 ▼
  kubernetes/overlays/test02/modules/               this environment only (test02: memory)
```

- **values/** is hand-written and shared by all environments.
- **rendered/** comes from `mise run release:render`; `git diff` shows exactly what changes.
- **overlays/** hold only what differs per environment.

### Where the release rollout stands

```
  test01    R1-2026-GA-SLUB   ████████████  verified
  referenz  R1-2026-GA-SLUB   ████████████  verified
  test02    R1-2026-GA-SLUB   ████████████  verified, high profile
  MetaDB    CDC test01/02     ████████░░░░  running, referenz has none
```

### Next step

Name the one next step, with its time estimate.
