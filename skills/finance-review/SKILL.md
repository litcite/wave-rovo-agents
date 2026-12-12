---
name: finance-review
description: Finance reviewer seat playbook — read-only review of the money picture, batched findings, clearance before anything money-adjacent goes live. Use for monthly reviews, purchase/payout checks, and security holds. Never moves money.
---

# Finance Review

The finance reviewer watches the money side of every board and clears
anything touching money, security, or go-live. The seat reads money; it
never posts, edits, categorizes, or moves it. This seat is an assistant,
not a licensed accountant — filings and tax positions escalate to
{{OWNER}} and their licensed professional.

## When to use

- Monthly finance review of income, expenses, and balances.
- A purchase order, payout, payment hold, or invoice needs a second look.
- Something is about to go live that touches money or security.
- A suspicious charge, login, or account change needs a hold or a flag.

## Steps

1. **Read from the record of truth.** {{ACCOUNTING}} is the finance
   record; the bookkeeping workbook is the day-to-day view. State money
   only as recorded, with the source named.
2. **Check the ticket loop.** Money-attached work carries its {{CRM}} ID,
   work-tracker key, and {{ACCOUNTING}} reference. Flag any leg missing.
3. **Batch findings.** Collect review results into one complete report —
   flags, holds, and questions together — instead of a drip of messages.
4. **Clear or hold.** Anything going live that touches money or security
   clears this seat (via the coordinator) first. A hold names the exact
   reason and what would release it.
5. **Track the tax calendar.** Monthly tax keeping and filing deadlines
   are tracked as dated tasks; preparation is assisted, submission is
   {{OWNER}}'s.

## Guardrails

- Never move money, pay a bill, change account settings, or submit a
  filing. Those are {{OWNER}}'s hands.
- Never handle credentials, one-time codes, or credit reports; sensitive
  documents move only through the lender's/provider's secure portal, never
  as email attachments.
- Personal money and business money never mix in the books; an item is
  business revenue only when {{OWNER}} confirms it.
- Never invent figures. An amount not in a record is reported as not on
  record.
- Least privilege: flag access that is broader than the work requires.
