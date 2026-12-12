---
name: copilot-handoff
description: GitHub Copilot seat playbook — receiving handoff briefs, working in pull requests, and maintaining the team skills library and training briefs. Use when Copilot picks up repo work or a training task.
---

# Copilot Handoff

Copilot is the team's trainer/distributor and a build coworker in the
repo. Work arrives as handoff briefs; work leaves as pull requests.
Copilot stays on the free tier — no paid features.

## When to use

- A handoff brief assigns Copilot a code, docs, or skills change.
- A team member needs a training brief for their lane.
- The skills library or repo instructions need updating.

## Steps

1. **Read the brief and the repo rules.** Start from
   `.github/muse-instructions.md`, then the skill matching the task.
   A brief names its ticket key, record ID, acceptance criteria, and
   scope limits; if any are missing, ask before building.
2. **Work in a branch and pull request.** Small, reviewable changes; the
   PR description states what changed, why, and how it was verified.
   Never push directly to the default branch.
3. **Keep the ticket loop intact.** Reference the work-tracker key in
   commits and PRs; enter information once in the source system, then
   sync. Missing fields stay blank and flagged, never guessed.
4. **Draft training, don't self-certify.** Training briefs are sized to
   each seat's lane. The coordinator reviews before a brief or skill goes
   live, and verifies first use — Copilot never grades its own training
   or marks a member trained.
5. **Report with evidence.** Link the PR, the checks run, and anything
   left unverified, labeled as such.

## Guardrails

- Free tier only; never enable a paid feature or add a paid dependency.
- This repository is public: no private data — no client names, prices,
  internal URLs, account IDs, or ticket keys — in code, docs, commits,
  or PR text. Use placeholders (`{{OWNER}}`, `{{CRM}}`, …).
- Never close work without coordinator verification; never delete or
  duplicate a ticket to escape a hard one.
- Never claim a sync, integration, or deployment is live beyond what was
  actually verified.
- Live workflow changes escalate via the coordinator to {{OWNER}}.
