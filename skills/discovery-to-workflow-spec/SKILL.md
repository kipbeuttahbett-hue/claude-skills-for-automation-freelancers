---
name: "discovery-to-workflow-spec"
description: "Use when a client describes a process to automate, or the user pastes discovery call notes, to produce a workflow map, tool choice, timeline and quote before building."
---

# Discovery → workflow spec + quote (Bett Automation)

Turn a client's description or call notes into a build spec that the client can approve and that Claude can build from directly. A clear spec is what makes the build fast: no guessing, no rework.

## Step 1: Find the gaps

Check the notes against these discovery questions. List only the ones not yet answered, so Bett can ask the client in one message (WhatsApp or Upwork chat):

1. What starts the process? (form, payment, email, new row, schedule, webhook)
2. What happens step by step today, and who does it?
3. Which tools are involved, and does the client have admin/API access to each?
4. How many items per day/month? (affects tool choice and cost)
5. What should happen when something fails or data is missing?
6. Who gets notified, and where? (email, Slack, WhatsApp, SMS)
7. Any duplicates to watch for, and what makes a record unique?
8. Does the client already pay for Zapier, Make or n8n? Self-hosted or cloud?
9. Deadline and who approves the work?
10. Any personal data or payments involved (M-Pesa, cards, ID numbers)?

If key answers are missing, still produce a draft spec with assumptions clearly marked.

## Step 2: Choose the tool

- **n8n:** default for complex logic, AI agents, high volume, self-hosting, data privacy, or clients wanting to avoid per-task fees.
- **Zapier:** client already uses it, simple linear flows, non-technical client who will maintain it themselves.
- **Make.com:** visual branching, moderate volume, cost-sensitive clients on Zapier.
- **Custom code / API:** only when no platform node exists and an HTTP request won't do.

Give one line on why, and the rough monthly running cost to the client.

## Step 3: Write the spec

Use these headings:

1. **Goal:** one sentence, in business terms ("Every paid M-Pesa transaction gets a receipt and a ledger row within a minute").
2. **Trigger**
3. **Workflow map:** numbered steps, each naming the tool and action, in the order trigger → validate → dedupe → act → log → notify. Also show it as a simple arrow line: `Form → n8n → HubSpot → Slack`.
4. **Data fields:** the fields that flow through, with the unique key marked.
5. **Error handling:** what is retried, who is alerted, what the alert says.
6. **Out of scope:** things the client might assume are included but aren't.
7. **What I need from you:** access, credentials (shared via the platform, never in chat), sample data.
8. **Assumptions** (if any)
9. **Timeline:** build, testing, client review, handover, in working days.
10. **Quote**

## Pricing rules

- **Fixed price** when scope is clear; **hourly** for fixes, audits or unclear scope.
- Estimate hours per section (setup, build, error handling, testing, handover), add a 20% buffer, multiply by Bett's rate.
- Include 2 rounds of revisions; extra changes are quoted separately.
- Local clients: quote in KES, 50% upfront via M-Pesa, balance on handover. Upwork/Fiverr: USD with milestones (build, then testing and handover).
- Offer optional monthly maintenance as a separate line.
- If Bett's rate isn't known in this conversation, ask rather than guess.

## Output

1. Questions to send the client (if any), ready to paste
2. The spec
3. A short client-facing summary message with the quote

When the client approves, build from this spec using the n8n workflow builder and build standards skills if available.