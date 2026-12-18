# Workforce Pell Policy Intelligence Platform

An AI-assisted policy intelligence platform for monitoring, validating, and visualizing Workforce Pell implementation across the United States.

**Live tools:** [Policy Workspace](https://workforce-pell-policy-lab.effortlessfable6.chatgpt.site/) · [Tableau dashboard](https://public.tableau.com/app/profile/anruo.wang5635/viz/WorkforcePellGrantStatewideImplementationTracker/Tracker?publish=yes) · [Institutional readiness checker](https://workforce-pell-checker.streamlit.app/)

The original State Tracker remains the foundation of the platform.

## What is Workforce Pell?

**Workforce Pell** expands Federal Pell Grant eligibility to certain high-quality, short-term workforce programs. Eligible programs are generally designed to be completed in roughly **8 to under 15 weeks** and must meet additional requirements related to workforce alignment, program quality, completion, job placement, credential value, and state/federal approval. The policy matters because it creates a new federal financing pathway for short-term training while also requiring states, institutions, workforce agencies, and employers to build much stronger approval, data, and accountability systems.


**Official reference:** [U.S. Department of Education — Workforce Pell Grant Final Rule Fact Sheet](https://www.ed.gov/media/document/workforce-pell-grant-final-rule-fact-sheet-114075.pdf)


## Latest implementation snapshot

**Public-record comparison: December 16, 2026; synchronized December 18, 2026.**

| Metric | November 17 | December 16 |
|---|---:|---:|
| Federally approved programs on the public record | 35 | 50 |
| Institutions represented | 17 | 27 |
| States with federal approvals | 7 | 11 |

Of the 50 records, 25 are classified as ED-announced and 25 as state-roster documented in the current comparison. These are public-record matches, not a comprehensive independent federal audit. The December 17 report of a 17th North Carolina approval is excluded pending program identification. Federal approval is not evidence of Pell disbursement.

**Tableau snapshot (December 18):** 49 states coded Stage 1–5, 39 at Stage 3 or higher, 15 at Stage 4 or higher, and one at Stage 0. Stage 0 does not prove inactivity. [View the updated live Tableau dashboard](https://public.tableau.com/app/profile/anruo.wang5635/viz/WorkforcePellGrantStatewideImplementationTracker/Tracker?publish=yes).

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/9f1cb746-1cb3-4995-a1c2-9a119396afc0" />
<sub>Dashboard illustration (December 18, 2026).</sub>

## What the tracker answers

- How far has each state progressed in implementing Workforce Pell?
- Which states have opened applications, approved programs, or reached student access?
- Which approvals are state-level versus final federal approvals?
- Which institutions and occupations are represented in approved programs?
- What material implementation events changed a state's status over time?
- Where are data infrastructure, governance, and institutional readiness creating bottlenecks?

## Analysis: Capacity or Need?

Using the tracker's data frozen on 2026-11-17, a state-level analysis asks whether early Workforce Pell progress reflects existing state capacity or student need. Early implementation appears to track capacity more than need. See [`analysis/`](analysis/README.md) for findings, figures, and methods.

## Readiness checker

A public self-check tool lets institutions enter a short-term program's details and see which federal Workforce Pell requirements it appears to meet, which it fails, and which still need confirmation, along with their state's current stage from this tracker. Every rule cites the U.S. Department of Education's Workforce Pell FAQs (October 2026).

**Try it:** [workforce-pell-checker.streamlit.app](https://workforce-pell-checker.streamlit.app/) · Code, rules, and tests: [`checker/`](checker/README.md)

## Policy Workspace

[Open the Workforce Pell Policy Workspace](https://workforce-pell-policy-lab.effortlessfable6.chatgpt.site/). The interactive research workspace (built by ChatGPT Astra 6.3) brings together my original datasets stored in Google Sheets, which contain state implementation status, program approvals, event history, a review queue, evidence tracking, QA and weekly policy briefing drafts. It is designed as a multilingual interface for English, Chinese and Spanish. This Workspace is intended for a more interactive and accessible demonstration of all the data behind.

The workspace and Google Sheets currently maintain separate stores. December 18 data were reconciled through an assisted synchronization, not a live API integration. Google Sheets remains the publication backend for Tableau. The Workspace's hosted implementation is not included in this repository.

## Current architecture

**Research workspace:** [Policy Workspace](https://workforce-pell-policy-lab.effortlessfable6.chatgpt.site/)  
**Visualization:** [Tableau Public](https://public.tableau.com/app/profile/anruo.wang5635/viz/WorkforcePellGrantStatewideImplementationTracker/Tracker?publish=yes)  
**Operational backend:** [Google Sheets](https://docs.google.com/spreadsheets/d/1rhVtZF4VRqX-_yOFa4gCSe73H8bMqkhNPm9U_hHtNrM/edit?usp=sharing)  
**Monitoring:** Python + OpenAI-assisted source discovery/extraction  
**Quality control:** Human review before authoritative state-status changes  
**Readiness checker:** [Streamlit app](https://workforce-pell-checker.streamlit.app/)

This project combines policy research, a structured Google Sheets backend, Tableau visualization, and an AI-assisted human-in-the-loop monitoring workflow. The goal is not only to show **where each state stands**, but also **what changed, what evidence supports the status, which programs are approved, and how implementation capacity differs across states**.

### Monitoring architecture

```mermaid
flowchart TD
    A["Official sources / Web search / Manual URL"] --> B["Python monitoring: retrieval, classification, extraction, QA"]
    B --> C["Google Sheets Review Queue"]
    A --> D["Policy Workspace: assisted evidence monitoring"]
    D --> E["Workspace review queue and evidence records"]
    C --> F["Analyst review / publication decision"]
    E --> F
    F --> G["Google Sheets publication tables"]
    F --> H["Policy Workspace research tables"]
    H -. "Assisted reconciliation, not live sync" .-> G
    G --> I["Tableau Public: refresh and republish"]
    H --> J["Weekly policy briefing drafts"]
    G -. "State context" .-> K["Streamlit readiness checker"]
```

The local Python pipeline appends candidates only; it does not automatically publish authoritative status changes. Workspace review labels may reflect AI-assisted source comparison rather than independent primary-source verification. The diagram shows logical workflow boundaries, not an implemented automated connector between stores.

## Core tables

- `State_Status` — one row per state; authoritative current snapshot
- `Event_History` — one row per material implementation event
- `Approved_Programs` — one row per approved program
- `Review_Queue` — one row per AI/manual candidate awaiting review
- `Capacity_Building` — one row per capacity-building grant or technical-assistance intervention
- `National_Summary` — national headline counts with methodology notes
- `Federal_Guidance` — structured federal implementation guidance

See [`docs/data-model.md`](docs/data-model.md) for details.

## Implementation stages

| Stage | Label | Meaning |
|---|---|---|
| 0 | Not yet reviewed | State has not yet been systematically verified (does **not** mean no activity), or was reviewed and no public activity was found |
| 1 | Planning / systems build | Governance, data, and implementation systems are being prepared |
| 2 | Framework issued / rulemaking | Formal policy, guidance, or certification framework is public |
| 3 | Applications open | Institutions/programs can submit for state review |
| 4 | Programs approved | At least one program has formal approval; approval level is tracked separately |
| 5 | Operational / student access | Students can actually access Workforce Pell through approved programs |

Important: Stage 4 intentionally includes both state-approved and federally approved programs. Approval level is tracked separately in `Approved_Programs` and related fields.

## Data-quality principles

1. **Unreviewed is not inactive.** Stage 0 is a research-status flag, not a policy-status claim.
2. **State approval ≠ federal approval.** These are recorded separately.
3. **Material event ≠ stage change.** An event can matter without changing the state's stage.
4. **Event date ≠ publication date ≠ detection date.** Date basis is explicitly recorded.
5. **The local Python pipeline never directly overwrites authoritative state status.** Candidate updates go through review; assisted Workspace-to-Sheets imports preserve review status and verification limitations.
6. **Provenance is part of the data model.** State, event, source URL, evidence excerpt, and analyst decision should remain traceable.

## Repository structure

```text
workforce-pell-state-tracker/
├── README.md
├── requirements.txt
├── .env.example
├── .gitignore
├── config/
│   └── states.json
├── docs/
│   ├── methodology.md
│   ├── stage-taxonomy.md
│   ├── data-model.md
│   ├── workflow.md
│   ├── decisions.md
│   ├── monitoring-pipeline.md
│   ├── policy-workspace.md
│   ├── tableau-build-log.md
│   └── security.md
├── src/
│   ├── README.md
│   ├── __init__.py
│   ├── main.py
│   ├── pipeline.py
│   ├── search.py
│   ├── fetch.py
│   ├── classify.py
│   ├── extract.py
│   ├── validation.py
│   ├── dedupe.py
│   ├── sheets.py
│   ├── state_detection.py
│   ├── taxonomy.py
│   ├── models.py
│   ├── config.py
│   └── logging_config.py
├── tests/
│   ├── __init__.py
│   ├── helpers.py
│   ├── test_dedupe.py
│   ├── test_manual_ingestion.py
│   ├── test_search.py
│   ├── test_sheets.py
│   └── test_validation.py
├── data/
│   └── README.md
├── tableau/
│   └── README.md
├── screenshots/
│   ├── README.md
│   └── tableau-overview-2026-10-21.jpg
├── analysis/
│   ├── README.md
│   ├── requirements.txt
│   ├── notebooks/
│   ├── data/
│   └── figures/
└── checker/
    ├── README.md
    ├── app.py
    ├── eligibility.py
    ├── test_eligibility.py
    ├── TEST_LOG.md
    └── requirements.txt
```

## Roadmap

Planned next steps, roughly in priority order:

1. **Expand automated monitoring from 5 pilot states to all 50.** The monitoring pipeline currently runs as a
   five-state pilot (North Carolina, Iowa, Pennsylvania, Illinois, California), selected as early movers when the
   pipeline was built in August 2026. Each state adds one AI web-search call per run, so scaling to 50 states
   increases API cost roughly tenfold, and every candidate still requires human review in `Review_Queue`.
   Scaling will be phased:
   - Build a verified list of each state's lead-agency domains (many are not on `.gov`, e.g., technical college
     systems and higher-education boards).
   - Remove the five-state limit in `src/config.py`.
   - Run a dry run to estimate cost and review volume, then set cadence by stage (e.g., weekly for states with open
     applications or approvals, monthly for states still planning).
2. **Broaden source coverage.** Search is currently limited to each state's official domains. U.S. Department of
   Education announcements, institution pages, and news coverage have been key evidence in manual verification and
   should be added as labeled secondary sources.
3. **Verify student access (Stage 5).** No state yet meets the Stage 5 evidence standard. Track institution
   enrollment pages and disbursement announcements first in states with federally approved programs
   (e.g., North Carolina, Texas, Iowa).
4. **Close data gaps.** Florida's eight public-record matches are now represented. Verify secondary-source records against primary sources, reconcile New Jersey program identities, and resolve the North Carolina and Indiana pending leads.
6. **Unify data governance.** Design a controlled, auditable Workspace-to-Sheets synchronization with a single authoritative publication store; validate semantic deduplication and preserve review gates.
5. **Refresh the analysis** after the next round of state decisions in early 2027, and compare results with the
   2026-11-17 snapshot.

## Portfolio framing

> Built an AI-assisted policy intelligence platform integrating a state-level implementation taxonomy, provenance-aware data model, Python monitoring pipeline, interactive research workspace, Tableau visualization, institutional eligibility self-check, and reproducible policy analysis.

## Status

Active project. Policy Workspace, Google Sheets and Tableau were updated in the December 18 release. The November 17 analytical dataset remains frozen for reproducibility.
