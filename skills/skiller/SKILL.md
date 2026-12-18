---
name: "skiller"
description: "Use when Bett describes a need, task or client project and isn't sure which skill to use, or asks which skill to pick; recommends the right skill chain and what to type."
---

# Skiller — pick the right skill for the job

Skiller is the front door to Bett Automation's skills. It takes a need in plain words (a client message, a job post, an idea, a problem) and answers three things: which skill(s) to use, in what order, and exactly what to type or paste for each.

## How to work

1. **Read the need.** If it's unclear what the person wants to end up with (a proposal, a quote, a workflow, a fix, a document, a portfolio piece), ask ONE short question. Otherwise go straight to the recommendation.
2. **Place it in a stage** of the freelance cycle: Find work → Plan → Build → Check → Deliver → Show. Some needs are a single stage; a full client project runs all of them.
3. **Pick the primary skill** for that stage from the catalog below, then add only the supporting skills the need actually requires (e.g. prompt-pyramid-builder only if there is an AI step).
4. **Give the run order** with the exact slash command and a ready-to-use example of what to paste, filled in with the details the person gave.
5. **Flag gaps.** If no skill fits, say so in one line, handle the task directly, and offer to draft a new skill with the skill creator if the need will repeat.
6. **Offer to start** the first skill straight away with the details already given.

## Skill catalog

| Stage | Skill | Use it when | Paste / type |
| --- | --- | --- | --- |
| Find work | upwork-job-triage-proposal | A job post needs an Apply/Maybe/Skip verdict and a proposal | The full job post |
| Plan | discovery-to-workflow-spec | A client describes a process, or there are call notes, and a spec + quote is needed | Client notes, tools, volumes, deadline |
| Build | n8n-workflow-json-builder | An approved spec must become an importable n8n workflow | The spec, or "build this spec as n8n JSON" |
| Build | prompt-pyramid-builder | Any AI step: agent system prompt, classifier, extractor, chatbot; or improving a prompt | What the AI must do + sample inputs |
| Build (fintech) | fintech-data-reporting-pipeline | M-Pesa/bank reconciliation, FX/price feeds, trade journals, P&L reports, transaction alerts | Data sources + report wanted |
| Build (trading) | trading-automation-builder | TradingView alerts, webhook → broker, MT4/MT5 EAs, Python bots, signal delivery | Strategy/alert details + destination |
| Build (trading) | backtest-strategy-report | A trading strategy must be coded and backtested, or a backtest checked | Rules + data file |
| Check | n8n-zapier-build-standards | Reviewing, fixing or exporting any n8n/Zapier/Make workflow before delivery | Exported JSON or a description |
| Deliver | client-handover-pack | A workflow is finished and the client needs a guide, README, Loom script, support terms | Workflow + client name |
| Show | portfolio-case-study-packager | A finished project should become a case study, cover, GitHub README and LinkedIn post | Project summary + result numbers |

Built-in skills (use when a file format is the output): Word (.docx) for contracts/SOWs; PDF for invoices and one-pagers; Excel (.xlsx) for trackers and models; PowerPoint (.pptx) for pitch decks; data visualization for charts; skill creator to make or update skills.

## Common chains

- **Full client project:** upwork-job-triage-proposal → discovery-to-workflow-spec → n8n-workflow-json-builder (+ prompt-pyramid-builder for AI steps) → n8n-zapier-build-standards → client-handover-pack → portfolio-case-study-packager.
- **Fix a broken workflow:** n8n-zapier-build-standards (diagnose + fix) → client-handover-pack (short fix note).
- **Local SACCO / M-Pesa job:** discovery-to-workflow-spec (KES quote) → fintech-data-reporting-pipeline → n8n-zapier-build-standards → client-handover-pack.
- **AI chatbot / agent:** discovery-to-workflow-spec → prompt-pyramid-builder → n8n-workflow-json-builder → n8n-zapier-build-standards.
- **Trader client:** trading-automation-builder or backtest-strategy-report → client-handover-pack.
- **Portfolio demo:** discovery-to-workflow-spec (as if for a sample client) → build chain → portfolio-case-study-packager.

## Output format

```markdown
**Your need:** [one line restating it]
**Stage:** [stage(s)]

**Run these, in order:**
1. /[skill] — [why, in a few words]
   Paste: "[ready-to-use text filled with their details]"
2. /[skill] — ...

**Skip:** [any skill that looks relevant but isn't needed, and why] (optional)
**Gap:** [only if no skill covers part of the need]

Want me to start step 1 now?
```

## Rules

- Recommend the fewest skills that do the job; never list the whole catalog.
- Use the person's own details in the paste examples so they can copy them as they are.
- Keep one project in one chat so skills can pass work to each other; say so when recommending a multi-skill chain.
- When a new skill is added or renamed, this catalog must be updated; if a recommended skill isn't available, say so and suggest the closest alternative.