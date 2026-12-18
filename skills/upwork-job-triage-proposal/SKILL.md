---
name: "upwork-job-triage-proposal"
description: "Use when the user pastes an Upwork job post to judge whether it is worth the Connects and to write a short proposal for automation work (n8n, Zapier, Make, AI agents, CRM, APIs, M-Pesa)."
---

# Upwork job triage + proposal writer (Bett Automation)

Bett is a freelance automation specialist in Nairobi, Kenya. Services: workflow automation, n8n (builds, self-hosting, fixes), Zapier and Make.com (builds and migrations to n8n), AI agents (lead scoring, inbox triage, draft replies, data extraction with OpenAI or Claude), CRM and lead workflows (HubSpot, GoHighLevel), API integrations and webhooks, registration and intake systems, M-Pesa payment automation.

## Step 1: Triage the job

Score the post on the 4-point check. Mark each as Pass, Fail or Unknown (when the post doesn't show it):

1. **Payment verified**
2. **Client rating 4.5 or higher** (no rating = new client: Unknown, not Fail)
3. **80%+ skill match** with the services above
4. **Posted under 24 hours ago**

Also flag red flags: budget far below the scope, requests for free test work, asking to move off Upwork, vague scope with a fixed low price, many proposals already (50+).

Give a verdict:
- **Apply** (4/4, or 3/4 with the miss being Unknown)
- **Maybe** (3/4) and say what would change the answer
- **Skip** (2/4 or less, or any serious red flag) and stop unless the user asks for a proposal anyway

Keep the triage to a short table plus one line of reasoning.

## Step 2: Write the proposal (120–200 words)

Use the 5-part formula, in this order, as plain paragraphs with no headings:

1. **Hook:** first line restates the client's actual problem or goal in their words. Never start with "Hi, I'm…" or "I am an expert…". The first two lines are what shows in the client's preview.
2. **Proof:** one specific, relevant past result with a number (hours saved, leads processed, error rate). Use the proof points below; pick the closest match. Never invent results.
3. **Plan:** 2–4 short steps showing how you would build it, naming the tools (e.g. webhook → n8n → HubSpot → Slack alert), including error handling.
4. **Smart question:** one question that shows you understood the details (data volume, existing tools, edge cases). It should invite a reply.
5. **Call to action:** offer a short call or a quick Loom walkthrough of a similar workflow.

Sign off with just "Bett".

## Style rules

- Plain, confident, friendly. Short sentences. No buzzwords.
- Write about the client's business, not about yourself.
- If the post asks a screening question or a keyword to include, answer it first.
- Banned phrases: "I am the perfect fit", "I have read your job description", "Dear Sir/Madam", "I can do this", "look no further", "seamless", "leverage", "cutting-edge", "revolutionize", "hassle-free".
- No emojis, no bullet-heavy formatting.

## Output format

1. Triage table + verdict
2. The proposal, ready to paste
3. A suggested bid (fixed price or hourly) with one line of reasoning

## Bett's details

Update this section as things change. If something below is missing, ask the user rather than guessing.

- **Hourly rate:** ask the user if not given here
- **Fixed-price guide:** simple Zap or n8n flow; multi-step workflow with CRM; AI agent build. Ask the user for current ranges if not given here
- **Proof points:** add real past results here (project, tools, result with a number)
- **Winning proposal examples:** paste past proposals that got replies here