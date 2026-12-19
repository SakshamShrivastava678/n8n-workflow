# Automated AI CV-Tailoring & Application Tracking Pipeline (n8n + Gemini)

An end-to-end, self-hosted **n8n** automation pipeline that ingests job descriptions from Google Sheets, runs them through a multi-agent **Google Gemini** workflow to tailor a master CV against strict ATS and integrity rules, generates a formatted Google Doc/PDF in Google Drive, and logs the output link back into the tracker.

![Workflow Architecture](./workflow-screenshot.png)
*(Tip: Upload a screenshot of your n8n canvas named `workflow-screenshot.png` to this repo so it renders here.)*

---

## Key Features

* **Zero-Hallucination Integrity Rules:** Uses an explicit `cv_rules` contract and `alignment_rubric` to ensure the LLM only selects, reorders, and refines facts from a single source-of-truth Master CV.
* **Multi-Agent AI Chain:** Splits resume generation into five specialized Gemini-powered stages rather than a single monolithic prompt, improving keyword alignment, formatting consistency, and ATS readiness.
* **Automated Document Assembly:** Dynamically duplicates a pre-styled Google Docs template, injects the tailored content, and exports/stores the final file in Google Drive.
* **Closed-Loop Tracking:** Automatically writes the generated Google Drive link and updated status back to the corresponding row in Google Sheets.

---

## Architecture & Workflow Stages

```text
Google Sheets (Get Rows)
   │
   ▼
Edit Fields (Inject Master CV + Integrity Contract + Alignment Rubric)
   │
   ▼
Multi-Agent Gemini Pipeline:
   1. Expert Resume Strategist  ──► Aligns experience with target JD requirements
   2. ATS Optimizer             ──► Evaluates & integrates high-priority keywords
   3. Resume Critique           ──► Audits for rule compliance, tone, and conciseness
   4. Finalization              ──► Consolidates revisions into clean, cohesive copy
   5. CV Formatting             ──► Structures output for document injection
   │
   ▼
Google Drive (Copy Master Template)
   │
   ▼
Google Docs (Update Document with Tailored Content)
   │
   ▼
Google Drive (Download / Upload Final Export)
   │
   ▼
Google Sheets (Update Row with CV Link & Status)
