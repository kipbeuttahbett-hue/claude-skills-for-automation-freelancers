# Step 1–2 · Skiller → Discovery spec + quote

> Demo project — "Greenfield Academy, Nairobi" is a fictional client used to show the skill chain.

## 0. Skiller (which skills to run)

**Your need:** A school wants parent registrations from a Google Form, with no duplicates, a Sheet, a WhatsApp confirmation and a daily admin summary.
**Stage:** Plan → Build → Check → Deliver → Show (full client project)

**Run these, in order:**
1. `/discovery-to-workflow-spec` — turn the request into a spec and a KES quote
2. `/n8n-workflow-json-builder` — build the approved spec as importable n8n JSON
3. `/n8n-zapier-build-standards` — Done/Missing review before the client sees it
4. `/client-handover-pack` — guide for the school office + README + Loom script
5. `/portfolio-case-study-packager` — case study, cover, LinkedIn post

**Skip:** `prompt-pyramid-builder` (no AI step), `fintech-data-reporting-pipeline` (no payments in scope).

---

## 1. Questions to send the client

```text
Hi! Thanks for the details. A few quick questions so I can finalise the plan:
1. What makes a registration unique — the student's birth certificate number, or name + date of birth?
2. Roughly how many registrations do you expect per day at peak?
3. Which WhatsApp number should confirmations come from — a school number we can register on WhatsApp Business Platform, or is SMS fine as a backup?
4. Who should get the daily summary, and at what time (e.g. 7:00 pm to the admin office email)?
5. Should parents be able to correct a registration, or does the office handle changes?
6. Who will approve the work before it goes live?
```

## 2. Tool choice

**n8n (self-hosted)** — no per-task fees during the January peak, full control of student data, and WhatsApp via the official Cloud API.
Running cost to the school: ~USD 5–7/month server + Meta's per-message charge for WhatsApp utility messages (small; check current Meta pricing for Kenya). SMS backup via Africa's Talking is pay-as-you-go.

## 3. The spec

1. **Goal:** Every parent who registers gets a WhatsApp confirmation with a registration number within a minute, and the office sees a clean, duplicate-free list.
2. **Trigger:** New Google Form response (form writes to the "Responses" sheet; n8n polls every minute).
3. **Workflow map:**
   1. Google Sheets trigger — new response row
   2. Edit Fields — trim names, title-case, phone to 2547XXXXXXXX, birth cert no. uppercase
   3. IF — required fields present and phone valid → else mark row "Needs review" + alert office
   4. Google Sheets lookup — does the birth certificate number already exist in "Students"?
   5. IF duplicate → mark row "Duplicate", WhatsApp parent "already registered, ref GA-2027-0123"; stop
   6. Code — generate registration number `GA-2027-####` (next in sequence)
   7. Google Sheets append — row to "Students"
   8. WhatsApp Cloud API — approved template "registration_confirmed" with child name + reg no.
   9. Google Sheets update — response row status "Registered", timestamp
   10. Run log row; on any error → error workflow (email alert to Bett + office)
   11. Separate schedule (19:00 daily) — count today's registrations, duplicates, needs-review → email summary to admin

   `Google Form → Sheet → n8n → Students sheet → WhatsApp → Daily email`
4. **Data fields:** **birth_cert_no (unique key)**, student_name, date_of_birth, grade_applying, parent_name, parent_phone, parent_email, submitted_at, reg_no, status.
5. **Error handling:** WhatsApp and Sheets calls retry 3× (5 s apart). Failures go to the error workflow: email "Registration for [student] failed at [step]: [error]". Rows never get lost — failed rows stay "Pending" and are retried on the next run.
6. **Out of scope:** fee payments, student portal/logins, changing the Google Form design, SMS bulk messaging, data migration of past years.
7. **What I need from you:** editor access to the form and sheet; a WhatsApp Business Platform number (I'll guide setup); admin email for summaries; 5 sample registrations.
8. **Assumptions:** birth certificate number is unique; ≤ 150 registrations/day; school approves the WhatsApp message template wording.
9. **Timeline (working days):** build 2 · testing 1 · client review 1 · handover 1 → **5 working days**.
10. **Quote:**

| Item | Hours |
| --- | --- |
| Setup (server, n8n, WhatsApp template) | 3 |
| Build (main workflow + daily summary) | 5 |
| Error handling + run log | 2 |
| Testing (good / bad / duplicate) | 2 |
| Handover (guide, video, training call) | 1 |
| **Subtotal** | **13** |
| +20% buffer | 2.6 → **15.6 hrs** |

At KES 2,500/hr (assumed local rate): **KES 39,000 fixed**, 2 revision rounds included.
Payment: **50% (KES 19,500) upfront via M-Pesa**, balance on handover.
Optional maintenance: **KES 3,000/month** (monitoring, fixes, template changes).

## 4. Client summary message

```text
Hi! Here's the plan for online registration:
• Parents register on your Google Form as usual
• Each new registration is checked for duplicates, given a number like GA-2027-0123, saved to one clean sheet, and the parent gets a WhatsApp confirmation within a minute
• The office gets a summary email every evening at 7 pm
Timeline: 5 working days. Price: KES 39,000 (50% upfront via M-Pesa, balance at handover), including 2 rounds of changes. Optional support: KES 3,000/month.
Shall I go ahead?
```
