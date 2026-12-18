# Step 3 · n8n workflow JSON builder — output

Three importable workflows (n8n → ⋯ menu → **Import from file**):

| File | What it does | Nodes |
| --- | --- | --- |
| `Greenfield - Registration - Google Form.json` | Form row → clean → validate → dedupe on birth certificate no. → GA-2027-#### → Students sheet → WhatsApp → status → run log | 15 |
| `Greenfield - Daily summary - Schedule.json` | 19:00 EAT → count today's registered / duplicate / needs-review → email office | 5 |
| `Greenfield - Error alerts - Error Trigger.json` | Any failure → email Bett + office → log | 5 |

## Setup before the client sees it

1. **Credentials** (create in n8n with exactly these names):
   - `Google Sheets Trigger - Greenfield`, `Google Sheets - Greenfield`, `Gmail - Greenfield` (Google OAuth)
   - `WhatsApp Cloud API - Greenfield` — Header Auth: `Authorization: Bearer <permanent token>`
2. **Replace placeholders:** `REPLACE_WITH_SHEET_ID`, `REPLACE_WITH_PHONE_NUMBER_ID`, `REPLACE_WITH_ADMIN_EMAIL`, `REPLACE_WITH_ALERT_EMAILS`.
3. **Sheet tabs:** `Form responses` (add columns `Status`, `Reg no`, `Processed at`), `Students`, `Run log`.
4. **WhatsApp templates** (Utility, English) submitted for approval: `registration_confirmed` ("Hi, {{1}} is registered at Greenfield Academy. Registration number: {{2}}.") and `registration_duplicate` ("{{1}} is already registered. Your registration number is {{2}}.").
5. On both main workflows: **Settings → Error workflow → Greenfield - Error alerts**. Then activate.
6. Check any node showing a version warning after import (node versions differ between n8n releases).

## Tests run on the dedupe + numbering logic

| Input | Expected | Result |
| --- | --- | --- |
| New student B200 | `new`, next number | ✅ `GA-2027-0008` |
| A100 already in Students | `duplicate`, existing number | ✅ `GA-2027-0007` |
| Missing student name | `invalid` → office review | ✅ |
| Phone `25412` | `invalid` → office review | ✅ |
| B200 submitted twice in one batch | 2nd is `duplicate` | ✅ `GA-2027-0008` |

Phone cleanup: `0712 345 678`, `+254712345678`, `712345678` → `254712345678` ✅

## Deliberate change from the spec

The spec said WhatsApp calls retry 3×. The builder rule is **no automatic retry on steps that create something** (a retried send can message a parent twice). WhatsApp sends fail fast to the error workflow instead; read-only Sheets calls and the summary email retry 3×. Flagged for the build-standards review.
