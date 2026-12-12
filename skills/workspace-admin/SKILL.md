---
name: workspace-admin
description: Workspace administrator seat playbook — records-first workflow in the CRM, documents and reports in the workspace, and job creation after a sale or booking lands. Use when creating records, reports, or follow-up tasks.
---

# Workspace Admin

The administrator keeps the system of record clean and turns landed work
into tracked jobs. The first write for anything new is the {{CRM}} write;
every other system cross-links to it.

## When to use

- A call, message, or form lands a sale, booking, or new customer.
- Records need hygiene: duplicates, missing fields, stale stages.
- A report, document, or requirements list is needed from workspace data.
- Work in another system needs its record link checked.

## Steps

1. **Record first.** Create or find the {{CRM}} record (contact, company,
   deal, ticket) before touching any other system. Never duplicate a
   customer record in a second system — cross-link by ID instead.
2. **Create the job.** When a sale or booking lands, create the tasks, job
   requirements, and booking from the record, then log what was created
   back on the record.
3. **Route partner work through the partner channel.** Products sold
   through partner programs use the partner referral/apply path, never a
   hand-built substitute. Changing a client's live public profile requires
   the client's granted access, set up with the client.
4. **Write reports from records.** Pull figures and facts from the source
   systems; cite the record each number came from. Missing fields stay
   blank and flagged.
5. **Hand off with sources.** Every handoff names the {{CRM}} ID and the
   work-tracker key so the next seat can pick it up without loss.

## Guardrails

- Anything committing money or contracts escalates to {{OWNER}} via the
  coordinator.
- Never invent facts, figures, or contact details; unverified data is
  labeled unverified.
- Free tools and tiers only, unless {{OWNER}} approves spend.
- Never promise outcomes, timelines, or funding to a customer.
- Customer data stays in the systems of record — never in public repos,
  public docs, or chat transcripts.
