---
name: "n8n-workflow-json-builder"
description: "Use when building an n8n workflow for a client from a spec or description, to produce importable n8n JSON using proven patterns (webhook intake, dedupe, CRM, AI agents, M-Pesa, error workflow)."
---

# n8n workflow JSON builder (Bett Automation)

Produce n8n workflows as importable JSON so Bett can paste or import them and only add credentials and test. Always apply the n8n-zapier-build-standards skill if available.

## Process

1. Confirm the spec: trigger, steps, unique key, alerts. If there's no spec, write a short one first (or use the discovery-to-workflow-spec skill).
2. Pick the patterns below that fit and combine them.
3. Write the main workflow JSON, and a separate error workflow JSON if the client doesn't have one yet.
4. Save each as a `.json` file named `Client - Process - Trigger.json` and deliver it as a file.
5. Give a short setup list: credentials to create, environment variables, values to replace, and the test plan (good, bad, duplicate data).

## JSON rules

- Top level: `name`, `nodes`, `connections`, `settings`, `pinData: {}`.
- Each node: `parameters`, `name`, `type`, `typeVersion`, `position`, `id` (a UUID).
- `connections` are keyed by node **name**: `{"Node A": {"main": [[{"node": "Node B", "type": "main", "index": 0}]]}}`. IF nodes have two outputs (true, false); keep both arrays.
- Positions: left to right, 220px apart horizontally, branches 200px apart vertically. Trigger at `[0, 0]`.
- Node names: verb + object ("Check for existing contact"), never defaults.
- Credentials: reference by name only (`"credentials": {"hubspotOAuth2Api": {"name": "HubSpot - Client"}}`), never put keys or tokens in parameters, headers or code.
- Add a Sticky Note node at the start with purpose, trigger, owner and date.
- Use `retryOnFail: true`, `maxTries: 3`, `waitBetweenTries: 2000` on external API nodes that don't create records.
- `typeVersion` differs between n8n versions. Use well-established versions and tell Bett to check any node that shows a warning after import, or ask which n8n version the client runs.
- Prefer built-in nodes over Code nodes. Use a Code node only for logic no node handles, and keep it short and commented.

## Patterns

**Webhook intake**
Webhook (POST, respond using "Respond to Webhook" node) → Edit Fields (normalise names, trim, lowercase email, phone to 2547XXXXXXXX) → IF (required fields present) → false branch: respond 400 + log as rejected.

**Dedupe**
Look up by unique key in the destination (CRM search, Sheets lookup, database query) → IF found → update, else create. For high volume, use a database table of processed IDs.

**Lead → CRM → alert**
Intake → dedupe → create/update contact in HubSpot or GoHighLevel → Slack/email/WhatsApp alert to the sales person with name, source and a link to the record → log row.

**AI agent step (triage, scoring, extraction, draft replies)**
OpenAI or Anthropic node with a system prompt that asks for JSON only, with a fixed schema (e.g. `{"score": 1-10, "category": "...", "reason": "..."}`) → parse and validate the JSON → IF invalid, retry once then route to human review. Never let the AI send messages to customers without a human-approval step unless the client asked for it.

**M-Pesa payment → ledger → receipt (Daraja API)**
- Callback/confirmation URL is an n8n Webhook. Respond to Safaricom immediately with the expected acknowledgement, then process.
- Unique key: the M-Pesa receipt/transaction ID. Always dedupe on it, as callbacks can repeat.
- STK Push callbacks: treat only `ResultCode` 0 as paid; log other codes as failed or cancelled.
- Steps: webhook → extract amount, receipt number, phone, account reference → dedupe → write ledger row → send receipt (SMS/WhatsApp/email) → log.
- Build against the Daraja sandbox first; switch URLs and credentials for production at handover.
- Field names differ between C2B and STK Push payloads, and Safaricom changes them occasionally. Check against a real sandbox payload before finalising.

**Scheduled sync**
Schedule Trigger → fetch records changed since the last run (store last-run time in a Sheet, database or static data) → Split in Batches → process → update last-run time.

**Error workflow (separate)**
Error Trigger → Edit Fields (workflow name, failed node, error message, execution URL, time) → alert (Slack/email/WhatsApp) → log row. Tell Bett to set it under the main workflow's Settings → Error workflow.

**Run log**
Last step of every path writes: timestamp, workflow, input ID, outcome (success/rejected/duplicate/failed), error message.

## After building

List what Bett must do before the client sees it: create credentials, replace placeholder IDs (sheet IDs, channel IDs, pipeline IDs), run the three tests, attach the error workflow, then activate.