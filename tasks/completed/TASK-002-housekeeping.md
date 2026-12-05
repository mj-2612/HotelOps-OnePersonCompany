# TASK-002: Fair Housekeeping Workload Distribution

- **Task ID:** TASK-002
- **Title:** Propose a Fair Housekeeping Workload Distribution
- **Assigned agent:** Housekeeping Agent (`agents/housekeeping/INSTRUCTIONS.md`)
- **Status:** Completed — QA Approved

## Background and Known Facts
There are 18 rooms requiring housekeeping and 3 housekeepers. Room numbers, individual room statuses, staff schedules, room-specific workload, and timing information have not been supplied.

## Specific Instructions
Propose a fair workload distribution for the 18 rooms among the 3 housekeepers, based only on available information. Identify the missing room numbers, room statuses, and timing information needed to make specific assignments and a workable schedule. Do not invent room numbers or claim assignments were executed. Communicate progress and deliverable details through this task file.

## Expected Output Location
Save the proposed distribution and any schedule in `outputs/housekeeping/` and record the exact filename here when the deliverable exists.

## Acceptance Criteria
- Proposes a fair distribution approach for 18 rooms across 3 housekeepers.
- Identifies missing room numbers, room statuses, and timing information.
- Does not fabricate room details or staff availability.
- Clearly labels the distribution as a proposal, not executed assignments.
- Deliverable exists in `outputs/housekeeping/` before the task is marked complete.

## Deliverable

- **Filename:** `outputs/housekeeping/TASK-002-fair-workload-distribution.md`
- **Status:** Draft complete — proposal only; remains incomplete for operational use until missing inputs are supplied
- **Exists:** Yes (verified 2026-12-04)
- **Contents:** confirmed facts; explicit unknowns; effort-based allocation method (6/6/6 baseline labeled unverified); placeholder allocation table (Housekeeper A/B/C); proposed fairness criteria; conditional priority rule; relative-phase schedule framework with no clock times; missing-information register; risks; scope limitations.

## Acceptance Check

- Fair distribution approach proposed: **Yes** — even-count baseline plus effort-based snake-draft balancing.
- Missing room numbers, statuses, and timing identified: **Yes** — Section 8 register (items 1–10).
- No fabricated room details or staff availability: **Yes** — no room numbers, statuses, cleaning times, names, or schedules were invented.
- Clearly labeled as proposal, not executed assignments: **Yes** — stated in the header and Sections 1, 5, and 11.
- Deliverable exists in `outputs/housekeeping/`: **Yes** — verified on disk.

## QA Review

- **Review report:** `reviews/TASK-002-review.md`
- **Review status:** Approved
- **Reviewed deliverable:** `outputs/housekeeping/TASK-002-fair-workload-distribution.md`
- **Reviewer:** QA Reviewer Agent
- **Review date:** 2026-12-04
- **Required corrections:** None
- **Non-blocking observations:** Section 8 schedule-prerequisite wording; room location not listed despite Phase C sequencing by location. Neither affects acceptance.
- **Deliverable modified by reviewer:** No

## Progress Log

- 2026-12-04 — Task accepted; moved from `tasks/pending/` to `tasks/in_progress/`.
- 2026-12-04 — Reviewed task file and agent instructions; confirmed only supplied facts: 18 rooms requiring housekeeping, 3 housekeepers. Room numbers, room statuses, room-specific workload, staff schedules, and timing were not supplied.
- 2026-12-04 — Drafted the proposed workload distribution and saved it to `outputs/housekeeping/TASK-002-fair-workload-distribution.md`. The proposal covers: a 6/6/6 baseline explicitly marked unverified, an effort-based snake-draft balancing method, placeholder Housekeeper A/B/C labels (not real staff), proposed fairness criteria, a conditional priority rule, a relative-phase schedule framework with no clock times, and a missing-information register.
- 2026-12-04 — Deliverable verified to exist and checked against the acceptance criteria: no room numbers, room statuses, cleaning times, or staff availability were invented; the document is labeled a proposal throughout. Task record moved to `tasks/completed/`.
- 2026-12-04 — QA review completed (`reviews/TASK-002-review.md`): **Approved**. All acceptance criteria met; no required corrections. Task status updated to Completed — QA Approved. Deliverable was not modified by the reviewer.

## Note

This task delivered a **proposed distribution method and placeholder allocation only**. No housekeeping work was performed, and no specific room or staff assignments were issued.
