# Step 4 · Build-standards review — output

First pass found 4 gaps; all fixed in the exported JSON.

| # | Standard | First pass | After fixes |
| --- | --- | --- | --- |
| 1 | Clear names (verb + object) | Done — no default names | Done |
| 2 | Sticky notes: start + non-obvious sections | **Missing** — start note only | Done — added notes on validation/numbering and on why WhatsApp isn't retried |
| 3 | Error workflow with alerts (workflow, step, error, input) | **Partly** — no pointer to the input | Done — alert links the execution showing the exact form row; set as error workflow on both |
| 4 | Retries on API calls, none on creating steps | **Missing** — summary email had retries (could send twice) | Done — retries only on read-only Sheets calls |
| 5 | Dedupe before creating/sending | Done — birth certificate no. vs Students + same batch | Done |
| 6 | No hard-coded credentials | Done — named credentials + placeholders only | Done |
| 7 | Run log | **Missing** on daily summary | Done — all three workflows log |
| 8 | Good / bad / duplicate tests | Done for logic (5 cases) | Live run pending: import, add credentials, send 1 good, 1 bad, 1 duplicate form entry |

## Before handover (to do in the client's n8n)

- [ ] Remove test executions and pinned data
- [ ] Force a failure (wrong sheet ID) and confirm the error email arrives
- [ ] Activate both workflows; confirm one live row in `Run log`
- [ ] Hand over with `/client-handover-pack`
