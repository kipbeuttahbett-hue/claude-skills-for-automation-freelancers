---
name: "n8n-zapier-build-standards"
description: "Use when building, reviewing, fixing or exporting an n8n, Zapier or Make.com workflow for a client, to apply Bett Automation's definition of done."
---

# Workflow build standards (Bett Automation)

Apply these standards to every client workflow, whether designing it, writing its JSON, reviewing one the user pastes, or fixing a broken one. When reviewing, report each item below as Done, Missing or Not applicable, then give the fixes.

## Definition of done

A workflow is finished only when all of these hold:

1. **Clear names.** Every node, step or module is renamed to say what it does, as verb + object: "Get new HubSpot contacts", "Filter paid M-Pesa transactions", "Send Slack alert". Never leave defaults like "HTTP Request1" or "Code".
2. **Sticky notes (n8n) or step notes (Zapier/Make).** One note at the start: purpose, trigger, owner, last updated. One note per section explaining any non-obvious logic.
3. **Error workflow with alerts.** n8n: a separate error workflow (Error Trigger → format message → Slack/email/WhatsApp alert) set in workflow settings. Zapier: error notifications on plus a Paths/filter fallback where useful. Make: error handlers on risky modules. The alert says which workflow, which step, the error and the input that caused it.
4. **Retries.** Retry on fail for any step that calls an external API (3 tries, increasing wait). Don't retry steps that would create duplicates.
5. **Dedupe step.** Before creating records or sending messages, check for an existing record by a unique key (email, phone, transaction ID, M-Pesa receipt number).
6. **No hard-coded credentials.** API keys, tokens and passwords live only in the platform's credentials store or environment variables. Never in Code nodes, URLs or notes. Flag any you find.
7. **Run log.** Each run writes a row (timestamp, input ID, outcome, error if any) to a Google Sheet, Airtable or database table the client can see.
8. **Tested with three kinds of data:**
   - Good data: the normal case
   - Bad data: missing fields, wrong formats, empty values
   - Duplicate data: the same input sent twice
   Record what happened in each case.

## Conventions

- Workflow names: `[Client] – [Process] – [Trigger]`, e.g. `Acme – Lead intake – Webform`.
- Keep sections left to right: trigger → validate → dedupe → act → log → notify.
- Use a Set/Edit Fields node early to normalise field names; work from those names afterwards.
- Phone numbers in Kenya: store in 2547XXXXXXXX format.
- Money: store amount and currency (KES or USD) as separate fields.

## Before handover

1. Remove test executions, pinned data and unused nodes.
2. Turn off any debug or test-only steps.
3. Export the workflow JSON (n8n) or share link/template (Zapier, Make) with credentials stripped.
4. Confirm the error workflow is attached and fires on a forced test failure.
5. Activate the workflow and confirm one live run appears in the run log.
6. Hand over to the client handover pack skill if it is available.