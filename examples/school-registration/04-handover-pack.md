# Step 5 · Client handover pack — output

> Demo client: Greenfield Academy, Nairobi (fictional). Sample data only.

---

## 1. Client guide — Online registration for Greenfield Academy

**What this automation does**
Every registration from your Google Form is checked, given a registration number (like GA-2027-0123) and saved to one clean list. The parent gets a WhatsApp confirmation within a minute, and the office gets a summary every evening.

**How it works**
`Parent fills Google Form → checked for missing details → checked for duplicates → numbered and saved → WhatsApp to parent → summary email at 7 pm`

**What you'll see day to day**
- New students appear in the **Students** tab of the registration sheet, with their number.
- In **Form responses**, each row shows a Status: *Registered*, *Duplicate* or *Needs review*.
- At 7:00 pm you receive an email: new students, duplicates blocked, and any forms to review.

**Where to check it's working**
Open the **Run log** tab. A healthy log has a new row for each registration, mostly "new", some "duplicate", and no "failed".

**When something goes wrong**
- *"Registration needs review" email:* a parent left out details or typed a wrong phone number. Call the parent, fix the row, and re-enter it through the form.
- *"Automation error" email:* something stopped the system (for example, WhatsApp was down). The registration is not lost. Forward the email to Bett.
- *Nothing in the Run log for a day that had registrations:* contact Bett.

**Things that will break it**
Renaming or deleting sheet columns or tabs · changing form questions · removing Bett's or the system's access to the sheet · the WhatsApp number being disconnected · the server subscription not being paid.

**Accounts and costs**
| Account | Owner | Monthly cost |
| --- | --- | --- |
| Google Workspace (form, sheet, email) | School | Already paid |
| n8n server | School (set up by Bett) | ~USD 5–7 |
| WhatsApp Business Platform | School | Meta per-message charge (small) |

---

## 2. Technical README

- **Workflows:** `Greenfield - Registration - Google Form` (17 nodes), `Greenfield - Daily summary - Schedule` (6), `Greenfield - Error alerts - Error Trigger` (5).
- **Trigger:** Google Sheets trigger on `Form responses`, polling every minute; summary at 19:00 Africa/Nairobi.
- **Logic:** normalise fields → read Students once → Code node validates (name, birth cert, grade, phone `254[71]` + 8 digits), dedupes against Students and the same batch, assigns next `GA-2027-####` → IF valid → IF duplicate → append Students → WhatsApp template → update response row → run log.
- **Unique key:** `birth_cert_no` (spaces removed, uppercase).
- **Fields:** reg_no, birth_cert_no, student_name, date_of_birth, grade_applying, parent_name, parent_phone (2547XXXXXXXX), parent_email, registered_at.
- **Credentials (names only):** Google Sheets Trigger - Greenfield · Google Sheets - Greenfield · Gmail - Greenfield · WhatsApp Cloud API - Greenfield (Header Auth).
- **Placeholders to set:** sheet ID, WhatsApp phone number ID, admin and alert emails.
- **WhatsApp templates:** `registration_confirmed`, `registration_duplicate` (Utility, en).
- **Errors:** both workflows use the error workflow → email + `Run log` row. WhatsApp sends are not retried (avoids double messages); read-only Sheets calls retry 3× / 2 s.
- **Tests:** see `02-build-notes.md` (new, existing duplicate, same-batch duplicate, missing name, bad phone).
- **Pause:** deactivate both workflows in n8n; form responses keep collecting and are processed when reactivated.
- **Change log:** 18 Dec 2026 — v1.0 demo build.

---

## 3. Loom walkthrough script (≈4 minutes)

| Part | Time | Say | Show |
| --- | --- | --- | --- |
| Intro | 0:00–0:15 | "This is your new online registration. Every form becomes a numbered, duplicate-free record, and parents get a WhatsApp confirmation." | Students tab with sample rows |
| Trigger | 0:15–1:15 | "Let's register a test student, like a parent would." | Fill and submit the Google Form on a phone |
| Follow it | 1:15–2:45 | "Within a minute it's checked, numbered and saved — and here's the WhatsApp the parent receives." | Form responses → Status *Registered*; Students tab new row; WhatsApp on phone |
| Duplicates & review | 2:45–3:30 | "If the same child is registered again, the parent is told their existing number. If details are missing, you get an email." | Submit duplicate + incomplete form; show statuses and email |
| Log & alerts | 3:30–3:45 | "The Run log shows every registration, and you'll get an email if anything stops." | Run log tab, sample error email |
| Close | 3:45–4:00 | "You have 14 days of free fixes. Message me any time, 8 am–6 pm EAT." | Contact details |

---

## 4. Support terms (suggested)

- 14 days of free bug fixes after handover (when it doesn't do what the spec says).
- New features or changes quoted separately.
- Optional maintenance: KES 3,000/month — monitoring, fixes, small changes, reply within 1 working day.
- Support: WhatsApp or email, Mon–Fri 8:00–18:00 EAT.

---

## Handover message (WhatsApp)

```text
Hi! Your online registration system is live 🎉
Attached: a short guide for the office, a 4-minute video walkthrough, and the technical notes.
Please submit one test registration and confirm you received the WhatsApp and see the student in the Students tab.
You have 14 days of free fixes. Once you're happy, the balance of KES 19,500 can be sent to our M-Pesa Till. Thank you for trusting us!
```
