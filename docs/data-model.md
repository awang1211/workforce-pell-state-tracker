# Data Model

The tracker separates tables by **grain** so current status, historical events, program records, and review candidates do not overwrite one another.

## State_Status

**Grain:** one row per state.

Authoritative current snapshot used by the Tableau map and state-level KPIs.

Key concepts:
- `Overall_Stage`
- `Stage_Order`
- framework/application status
- state-approved program count
- federally approved program count
- lead agency
- data readiness
- source and evidence strength
- approved-program summary
- student-funds usability
- occupation-list method
- UI wage-data access

## Event_History

**Grain:** one row per material implementation event.

Typical events:
- framework issued
- application portal opened
- deadline/review milestone
- state program approval
- federal program approval
- capacity-building grant
- implementation evidence

An event can be material without changing the state's stage.

## Approved_Programs

**Grain:** one row per program.

Tracks:
- state
- institution
- program
- industry / occupation
- program length
- state/federal approval dates
- approval level
- federal approval source
- verification flag
- student-funds usability
- actual enrollment start
- provenance

## Review_Queue

**Grain:** one row per candidate update awaiting analyst review.

Purpose: human-in-the-loop control layer for AI/manual ingestion.

## Capacity_Building

**Grain:** one row per grant, technical-assistance initiative, or capacity-building intervention.

Capacity funding must never be interpreted as program approval.

## National_Summary

**Grain:** one row per national snapshot date.

Purpose: maintain reproducible national headline counts and their methodology.

## Federal_Guidance

**Grain:** one row per federal implementation rule/guidance topic.

Purpose: preserve federal operational guidance separately from state implementation status.

## Policy Workspace crosswalk (2026-12-18)

| Workspace collection | Google Sheets tab | Matching key / handling |
|---|---|---|
| states | State_Status | State_Code; normalize Stage_Order and Overall_Stage; preserve baseline and comparison notes |
| reviews | Review_Queue | Candidate_ID; map pending/approved and date-basis labels |
| programs | Approved_Programs | Program_ID; distinguish state-only and federal approval; retain verification flags |
| events | Event_History | ID → Event_ID; Date → Event_Date; Detected → Detected_Date; Summary → Description; URL → Source_URL |
| national | National_Summary | As_of_Date; preserve dated methodology |
| drafts | No equivalent tab | Weekly briefing drafts retained in Workspace |

Capacity_Building and Federal_Guidance remain separate Sheets tables. Workspace state comparison metadata and baseline JSON are not wholesale copied into the publication schema. Program-level unknown dates and disbursement fields remain blank. The December import checked unique IDs and totals; semantic event overlap and primary-source coverage are not fully resolved.
