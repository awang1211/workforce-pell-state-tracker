# Workforce Pell Policy Workspace

[Open the research workspace](https://workforce-pell-policy-lab.effortlessfable6.chatgpt.site/)

## Purpose and boundaries

The Workspace supports state implementation monitoring, evidence records, program approvals, review queues, event history, national snapshots, QA and weekly policy briefing drafts. It is a hosted interactive workspace, separate from the Python source in this repository. English is the intended default language, with Chinese and Spanish options; full translation coverage has not been independently verified.

The Workspace and Google Sheets have separate data stores. Assisted reconciliation brings reviewed data into Sheets; Tableau is refreshed separately. No real-time integration or hosted Workspace source code is provided here.

## December 18 release

| Table | Rows after reconciliation |
|---|---:|
| State_Status | 50 |
| Review_Queue | 52 (34 approved, 18 pending) |
| Approved_Programs | 60 (50 federal, 10 state-only) |
| Event_History | 65 |
| National_Summary | 3 |

National comparison dated December 16: 50 federal public-record matches, 27 institutions, 11 states. This represents 15 additional matched records versus November 17, not necessarily 15 newly issued approvals. Four historical Florida programs were also backfilled into the program table.

## QA and open issues

Stable IDs and national program totals were checked after synchronization. Historical event semantic deduplication, independent primary-source checks, North Carolina's reported 17th approval, Indiana's Vincennes leads, New Jersey roster reconciliation and California/Massachusetts coverage remain open. Do not infer disbursement or Stage 5 from federal approval. Review status from the Workspace can reflect AI-assisted comparison, not necessarily human sign-off.

## Next steps

Design a governed single-source publication workflow with explicit review and audit controls; retain the existing Python candidate-only write contract. Keep the November 17 analytical export immutable.
