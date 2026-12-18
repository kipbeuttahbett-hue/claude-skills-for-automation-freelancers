---
name: "client-handover-pack"
description: "Use when an automation workflow is finished and needs handing over to the client: client guide, technical README, Loom walkthrough script and support terms."
---

# Client handover pack (Bett Automation)

A professional handover makes clients trust the work, own it and come back for more. Produce these four pieces from the spec, the workflow JSON or Bett's notes. Ask only for what's missing: client name, tools, where the run log and alerts go, and support terms.

## 1. Client guide (non-technical, 1–2 pages)

Write for a business owner, not a developer. Headings:
- **What this automation does:** 2–3 sentences in business terms.
- **How it works:** the flow as simple numbered steps or an arrow line (`Form → CRM → WhatsApp alert`).
- **What you'll see day to day:** where new records appear, what alerts look like.
- **Where to check it's working:** the run log location and what a healthy log looks like.
- **When something goes wrong:** what the alert means, what to check first, when to contact Bett.
- **Things that will break it:** renaming sheet columns, changing form fields, removing app access, expired passwords or API keys, unpaid platform subscriptions.
- **Accounts and costs:** which platforms it runs on, who owns each account, monthly running cost.

Make it as a doc so the client can download it as PDF or Word.

## 2. Technical README

For whoever maintains it later. Sections: overview, workflow names and links, trigger, step-by-step logic, data fields and unique key, credentials used (names only, never values), environment variables, error workflow and alerts, run log, test cases (good, bad, duplicate data and results), how to pause or turn it off, change log.

## 3. Loom walkthrough script (3–5 minutes)

Sections with rough timings:
1. Intro (15s): what we built and the result.
2. The trigger in action (60s): submit a real test item.
3. Follow it through (90s): show each tool updating.
4. The run log and alerts (45s).
5. What to do if something breaks (30s).
6. Close (15s): support terms and how to reach Bett.

Write what to say and what to show on screen for each part. Keep the language friendly and plain.

## 4. Support terms

Use Bett's terms if given; otherwise suggest these and mark them as suggestions:
- 14 days of free bug fixes after handover (bugs = it doesn't do what the spec says).
- Changes and new features quoted separately.
- Optional monthly maintenance plan: monitoring, fixes, small changes, with a response time.
- Support contact and working hours (EAT).

## Handover message

End with a short message for Upwork, email or WhatsApp that sends the pack, confirms the client has access to everything, asks them to confirm it's working, and, on Upwork, politely asks them to close the milestone and leave feedback if they're happy.

## Rules

- Never include passwords, API keys, tokens or real customer data. Use sample data in screenshots.
- Confirm the client owns the accounts the workflow runs on, or note clearly which ones are Bett's.