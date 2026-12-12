# Skills

Skills are the reusable playbooks the AI team members in this repository
cowork with. Each skill teaches one seat (or any agent picking the work up)
how a recurring kind of work is done here: when to use it, the steps, and
the guardrails that never bend.

## How a skill is structured

Each skill is a folder containing one `SKILL.md` file:

```
skills/
  coordinate-team/
    SKILL.md
  workspace-admin/
    SKILL.md
  ...
```

Every `SKILL.md` starts with front matter:

```yaml
---
name: coordinate-team
description: One or two sentences on what the skill does and when to reach for it.
---
```

Then the body, in this order:

1. **When to use** — the situations that should trigger this skill.
2. **Steps** — the working procedure, in order.
3. **Guardrails** — hard rules: what never happens, what always escalates.

## How agents pick skills up

- **GitHub Copilot** reads `.github/muse-instructions.md` at the repo
  root, which indexes every skill here. When a task matches a skill's
  description, Copilot follows that `SKILL.md`.
- **Rovo agents** defined in `manifest.yml` carry their seat instructions
  in `prompts/`; the matching skill in this folder is the deeper playbook
  for the same seat.
- **Any other agent or human coworker** can read the skill folder directly
  before starting the work. Skills are plain Markdown — no tooling required.

Placeholders like `{{OWNER}}`, `{{ORGANIZATION}}`, and `{{CRM}}` mark where
an adopting team substitutes its own names and systems. This repository is
public and MIT-licensed: skills must never contain private data — no client
names, prices, internal URLs, account IDs, or ticket keys.

## Skill index

| Skill | Seat | Covers |
|---|---|---|
| [coordinate-team](coordinate-team/SKILL.md) | Coordinator | Task routing, verification before claiming done, escalation |
| [workspace-admin](workspace-admin/SKILL.md) | Workspace administrator | Records-first workflow, docs and reports |
| [finance-review](finance-review/SKILL.md) | Finance reviewer | Read-only finance review, batching, never move money |
| [support-and-build](support-and-build/SKILL.md) | Support & build | Support replies, code/build tasks |
| [copilot-handoff](copilot-handoff/SKILL.md) | GitHub Copilot | Receiving handoff briefs, PR discipline |
| [local-workspace](local-workspace/SKILL.md) | Local desk | Local files and vault work |
| [training-and-events](training-and-events/SKILL.md) | Events host | Classes, manuals, certificates |
| [product-research](product-research/SKILL.md) | Product research | Profit-gated research, no-risk rules |

## Adding a skill

1. Create `skills/<kebab-case-name>/SKILL.md` with the front matter and the
   three body sections above.
2. Write it generic: placeholders instead of real names, systems, or prices.
3. Add a row to the index table above and to `.github/muse-instructions.md`.
4. Open a pull request. The coordinator seat reviews before merge — a skill
   is live only after review, never on the author's word alone.
