# wave-rovo-agents

An open-source Atlassian Forge app that defines a small AI "team" as
[Rovo agents](https://www.atlassian.com/software/rovo) — one agent per
operational seat, each with a versioned prompt file. The agents are
**prompt-only**: no custom actions, no custom code, nothing to secure
beyond the prompts themselves.

The idea: instead of one general-purpose assistant, model the seats a
small operation actually runs on — an operations manager who triages and
verifies, an administrator who guards the system of record, a finance and
security seat that is read-only on money, and so on — with shared rules
baked into every prompt (owner holds final decisions, never invent facts,
nothing closes without verification evidence, blocked work names its
unblocker).

## The eight seats

| Seat | Agent | Lane |
|---|---|---|
| Muse | Operations Manager | Triage across boards, status/blocker summaries, owner-decision flags |
| Gemini | Administrator | CRM record hygiene, reports, post-call job-creation checklists |
| Hana | CFO & Security | Money-side watch, tax-keeping reminders, clearance flags (read-only on money) |
| Claude | Support & Build | Technical support resolutions, implementation briefs |
| GitHub Copilot | Team Trainer | Skills library, ticket-discipline training briefs |
| Claude Cowork | Local Desk | Feedback intake turned into well-formed tickets |
| Wave Events Host | Instructor & HR | Class/event work, training library upkeep |
| Accio | Product Research | Candidate research, margin and policy checks |

Each seat's instructions live in [`prompts/`](prompts/), one Markdown file
per seat, referenced from [`manifest.yml`](manifest.yml) as Forge
`rovo:agent` modules. The prompts use generic placeholders
(`{{OWNER}}`, `{{CRM}}`, `{{ACCOUNTING}}`, example project keys) — adapt
them to your own stack before deploying.

## Entitlement preconditions (read first)

Installing this app does **not** activate Rovo. The target Atlassian site
must already have Rovo activated, which requires:

- a **paid** Jira and/or Confluence Cloud plan (Standard or above; the
  Free plan does not include Rovo), **or** an Atlassian demo development
  site / approved open-source project site with Rovo; and
- an organization admin on a **verified business domain**.

Rovo usage is metered in credits (included allowance varies by plan;
overage may bill per credit). Consider disabling pay-as-you-go overage or
setting a spending cap in Atlassian Administration before heavy use.

Note also that Forge-defined agents are not identical to Studio-created
agents: knowledge sources, surfaces, and agent-account identity configured
in Atlassian Studio are not captured in the manifest and remain
post-install configuration steps.

## Deploy

Prerequisites: Node.js and the
[Forge CLI](https://developer.atlassian.com/platform/forge/getting-started/)
(`npm install -g @forge/cli`), Forge CLI ≥ 10.6.0 for prompt resource
files, and an Atlassian site meeting the preconditions above.

```bash
# Register the app under your own account (generates a real app ID;
# replace the placeholder app.id in manifest.yml with the generated one)
forge register

# Validate the manifest
forge lint

# Deploy and install onto your site
forge deploy
forge install
```

For a free rehearsal, Atlassian's Forge demo development site includes
Rovo for a limited period:

```bash
forge site provision
forge deploy
forge install --demo-site
```

> **Schema status:** the manifest follows Atlassian's documented
> `rovo:agent` module fields as of December 2026. A few details (exact
> prompt-resource syntax, `icon` format, `conversationStarters` item
> shape) are flagged with comments in `manifest.yml` and should be
> confirmed with `forge lint` against the current manifest reference
> before first deploy.

## Project structure

```
manifest.yml     Forge app manifest — eight rovo:agent modules
prompts/         One instruction file per seat
docs/            Project documentation
LICENSE          MIT
```

## License

[MIT](LICENSE) © 2026 Wave of Entertainment LLC.

## Maintainer

Maintained by Wave of Entertainment LLC. Issues and pull requests welcome —
especially corrections to the Forge manifest schema as Atlassian's Rovo
agent platform evolves.
