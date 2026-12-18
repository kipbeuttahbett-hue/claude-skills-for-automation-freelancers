# Portfolio pack — Claude Skills for Automation Freelancers

> Own project (not client work). Numbers below come from the example run in `examples/school-registration/`.

## 1. Case study

### 11 Claude Skills that take a job from brief to handover in one chat

**The problem**
Every automation job repeats the same work: judging whether a job is worth bidding on, turning vague client notes into a spec and a quote, building to a consistent standard, writing handover docs and turning the result into portfolio material. Re-explaining the rules to an AI every time is slow and gives uneven results.

**What I built**
A pack of 11 Claude Skills, each holding one stage of my process: job triage and proposals, discovery → spec + quote, n8n workflow JSON builder, prompt design for AI steps, a build-standards reviewer, client handover, case-study packaging, plus fintech, trading and backtesting builders. A router skill, **Skiller**, reads any need and picks the right skills in order, with the exact text to paste.

**The result**
On a demo school-registration project, one chat produced a client-ready spec with a KES quote, **3 importable n8n workflows (28 nodes)**, a standards review that **caught and fixed 4 gaps** before any client would see them, **5 of 5 logic tests passing**, and a full handover pack. The same quality bar now applies to every job automatically.

## 2. Cover-image layout

- **Size:** 1600×1200 (Upwork/Fiverr) and 1200×627 (LinkedIn)
- **Background:** navy #0F172A; orange #FF6D5A accents; white text
- **Headline:** "Brief to handover in one chat"
- **Subheadline:** "11 Claude Skills • n8n • Zapier • Make"
- **Visual:** 6 boxes left to right with orange arrows — Triage → Spec → Build → Review → Handover → Case study — and a small "Skiller" box above pointing into the row
- **Badge (orange):** "4 gaps caught before delivery"
- **Footer:** "Bett • Automation" bottom-left

## 3. GitHub README

See the repository `README.md`.

## 4. LinkedIn launch post

```text
I stopped re-explaining my process to AI every time I start a project.

Instead, I packaged it into 11 Claude Skills — one for each stage of an automation job:
→ Is this Upwork job worth the Connects? Proposal written.
→ Client notes → spec, timeline and quote (KES or USD).
→ Spec → importable n8n workflow.
→ Review against my definition of done.
→ Handover guide, README and Loom script.
→ Case study and this kind of post.

A router skill, "Skiller", reads any request and tells me which skills to run, in order.

Test run on a demo school registration system: spec + quote, 3 n8n workflows, and a review that caught 4 gaps before a client ever saw them.

Takeaway: if you explain the same thing to AI more than twice, turn it into a skill.

If your team wants Claude set up around how YOU work, message me.

#ClaudeAI #automation #n8n #AIagents #freelancing
```

---

## Mini case study — the demo build itself

### School registration: every parent confirmed on WhatsApp, zero duplicates

**The problem:** A school (demo client) took registrations on a Google Form, then checked duplicates by hand and phoned parents to confirm.
**What I built:** Google Form → n8n → validation and duplicate check on birth certificate number → numbered GA-2027-#### record in Google Sheets → WhatsApp confirmation → 7 pm summary email, with an error workflow and run log.
**The result:** In testing, 5 of 5 cases handled correctly — new, existing duplicate, same-batch duplicate, missing name and bad phone — with no manual checking. *(Demo project — built to show a common school problem.)*
