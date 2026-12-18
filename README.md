# Claude Skills for Automation Freelancers

> 11 Claude Skills that take an automation job from job post to client handover — in one chat.
> Built by **Bett • Automation** (Nairobi, Kenya) for n8n, Zapier and Make.com work.

![cover](assets/cover.png)

## The problem

Automation freelancers repeat the same steps on every job: triage the job, scope it, quote it, build to a standard, document it, and show it off. Explaining those rules to an AI each time is slow and gives uneven results.

## How it works

Each skill holds one stage of the process. **Skiller** is the front door: describe a need and it tells you which skills to run, in order, with the exact text to paste.

```mermaid
flowchart LR
    S([Skiller<br/>picks the chain]) -.-> A
    A[upwork-job-triage-proposal<br/>Apply / Skip + proposal] --> B[discovery-to-workflow-spec<br/>spec + quote]
    B --> C[n8n-workflow-json-builder<br/>importable JSON]
    P[prompt-pyramid-builder<br/>AI steps] -.-> C
    C --> D[n8n-zapier-build-standards<br/>definition of done]
    D --> E[client-handover-pack<br/>guide + README + Loom]
    E --> F[portfolio-case-study-packager<br/>case study + post]
```

| Skill | Stage | What it does |
| --- | --- | --- |
| `skiller` | Any | Reads a need and recommends the skill chain + what to paste |
| `upwork-job-triage-proposal` | Find work | 4-point check (payment verified, rating 4.5+, 80% skill match, < 24 hrs) → Apply / Maybe / Skip + 120–200 word proposal |
| `discovery-to-workflow-spec` | Plan | Client notes → questions, tool choice, workflow map, timeline, quote (KES or USD) |
| `n8n-workflow-json-builder` | Build | Spec → importable n8n JSON using proven patterns (intake, dedupe, CRM, AI, M-Pesa, error workflow) |
| `prompt-pyramid-builder` | Build | 6-layer prompts for AI agents and n8n AI nodes, with a test set |
| `n8n-zapier-build-standards` | Check | Done / Missing review: names, notes, error workflow, retries, dedupe, credentials, run log, tests |
| `client-handover-pack` | Deliver | Client guide, technical README, Loom script, support terms, handover message |
| `portfolio-case-study-packager` | Show | Case study, cover layout, GitHub README, LinkedIn post — client details hidden |
| `fintech-data-reporting-pipeline` | Build | M-Pesa / bank reconciliation, FX feeds, P&L reports, transaction alerts |
| `trading-automation-builder` | Build | TradingView alerts, webhook → broker, MT4/MT5 EAs, Python bots — demo-first with limits |
| `backtest-strategy-report` | Build | Codes and backtests a strategy with costs and out-of-sample data; honest report |

## Example run: school registration (demo client)

Everything in [`examples/school-registration/`](examples/school-registration) came from one chat:

1. [`01-spec.md`](examples/school-registration/01-spec.md) — Skiller's recommendation, client questions, spec, KES 39,000 quote
2. [`02-build-notes.md`](examples/school-registration/02-build-notes.md) — 3 n8n workflows + setup list + test results (5/5)
3. [`03-standards-review.md`](examples/school-registration/03-standards-review.md) — 4 gaps found and fixed
4. [`04-handover-pack.md`](examples/school-registration/04-handover-pack.md) — client guide, README, Loom script, support terms
5. [`docs/case-study.md`](docs/case-study.md) — case study and LinkedIn post

**The workflows in n8n** (imported as-is; red icons = credentials not connected yet):

![Registration workflow](examples/school-registration/canvas/Greenfield%20-%20Registration%20-%20Google%20Form.png)

| Daily summary | Error alerts |
| --- | --- |
| ![Daily summary](examples/school-registration/canvas/Greenfield%20-%20Daily%20summary%20-%20Schedule.png) | ![Error alerts](examples/school-registration/canvas/Greenfield%20-%20Error%20alerts%20-%20Error%20Trigger.png) |

One-page PDFs of each workflow, with the details to fill in before use, are in [`examples/school-registration/canvas/`](examples/school-registration/canvas).

## Install a skill

1. In Claude: **Settings → Capabilities** → turn on *Code execution and file creation*.
2. Zip a skill folder (e.g. `skills/skiller/`) so the folder is at the root of the zip.
3. In Claude, open the skills page (**Customize → Skills**, or the **Plugins** page on newer versions), choose **+ → Create skill → Upload**, and pick the zip.
4. Call it with `/skill-name`, or just describe the task — Claude loads the skill whose description matches.

Full usage guide: [`docs/quick-guide.pdf`](docs/quick-guide.pdf). Menu names can change between app versions.

## Repo layout

```text
skills/<skill-name>/SKILL.md     the 11 skills
examples/school-registration/    one full project run (spec → JSON → review → handover, canvas screenshots + PDFs)
docs/quick-guide.pdf             how to call each skill, with sample use cases
docs/case-study.md               portfolio case study + LinkedIn post
assets/                          cover image
```

## Notes

- No credentials, API keys or real client data are included. The example client is fictional.
- n8n node versions differ between releases; check any node that shows a warning after import.
- Skills follow the open Agent Skills format (SKILL.md with name + description).

## Work with me

Need Claude set up around how your team works, or an automation built? **Bett • Automation** — n8n, Zapier, Make, AI agents, CRM and M-Pesa workflows.
[Upwork](https://www.upwork.com/freelancers/~012d5bef2439d7e6ce) · [LinkedIn](https://www.linkedin.com/in/bett-beuttah-b9777142a/)
