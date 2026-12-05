# TASK-003 — QA Review

- **Task ID:** TASK-003
- **Deliverable reviewed:** `outputs/guest_relations/TASK-003-room-319-leak-response-draft.md`
- **Reviewer:** QA Reviewer Agent
- **Review date:** 2026-12-04
- **Review type:** Initial review
- **Review status:** **Revision Required — Not Approved**

## Scope and Sources

- Task record: `tasks/completed/TASK-003-guest-relations.md` (as reviewed; subsequently reopened and moved to `tasks/in_progress/`)
- Deliverable: `outputs/guest_relations/TASK-003-room-319-leak-response-draft.md`
- Governing instructions: `agents/qa_reviewer/INSTRUCTIONS.md`, `agents/guest_relations/INSTRUCTIONS.md`, `AGENTS.md`
- No other source material (e.g., `baseline/`) exists in the repository. The task record is the sole authoritative source of the supplied facts.

The deliverable was **not modified** by the reviewer.

## Review Checks

| # | Check | Result |
|---|---|---|
| 1 | Acknowledges the continuing toilet leak in room 319 | **Pass** — subject line and opening paragraph reference the room 319 bathroom leak and that it continued after the repair understood to be complete. |
| 2 | Acknowledges the two-night reservation and compensation request | **Pass** — opening paragraph references the "two-night stay"; paragraph three states the compensation request has been noted. |
| 3 | Professional, empathetic, appropriate tone | **Pass** — courteous thanks, apology, acknowledgement of frustration/disruption, and a measured closing. |
| 4 | No compensation promise or claim of management authorization | **Pass** — paragraph three explicitly says compensation cannot be confirmed or approved in the reply; Section 7 restates this. |
| 5 | No invented names, dates, policies, or other facts | **Fail — see R1.** Most details are correctly bracketed or marked unknown, but Section 2 labels an unsupplied event ("after returning") as a confirmed fact. |
| 6 | Clearly labeled as a draft for management review, not sent | **Pass** — header line 5, Section 1, Section 5, and Section 7 all state the draft is not sent and requires management review. |
| 7 | Missing information and pre-send requirements clearly identified | **Pass** — Section 3 lists unknowns; Section 5 gives six pre-send steps including placeholders, internal action, compensation direction, repair history, brand/tone, and guest identity. |

## Required Correction

### R1 — "After returning" is presented as a supplied fact

- **Severity:** Low (factual accuracy)
- **Locations:**
  - Section 2, bullet 4 (line 24): "The guest **says the leak continued after returning**."
  - Section 3, bullet 3 (line 32): "Exact stay dates, arrival/departure dates, or when the repair and the guest's return occurred."
- **Finding:** The task states only that "a toilet leak continued after a previous repair was reported as completed." It does not state that the guest left the room and returned. Section 2 is explicitly headed "Confirmed Facts (Supplied)," so "after returning" and "the guest's return" assert an unsupplied event as fact.
- **Reason:** This violates the requirement to remain grounded in supplied facts and not invent guest details. Although the guest-facing draft text does not mention returning, the supporting record is inaccurate and could propagate into later versions or other documents.
- **Exact requested correction:**
  - Replace the Section 2 bullet with: "The guest **says the leak continued after the previous repair**."
  - Replace the Section 3 bullet with: "Exact stay dates, arrival/departure dates, and when the repair occurred and the continuing leak was reported."
  - Remove any other implication that the guest left and returned, unless that detail is supplied and confirmed.

## Optional Observation (Non-Blocking)

- **Section 4, paragraph three (line 51):** "Your request will be recorded and reviewed through the appropriate process" is a forward commitment about an internal process. It is already accompanied by a **[verify]** note, so this is not a required correction. When the draft is finalized, either confirm that this process exists and is the correct route, or soften the wording so it does not imply an unconfirmed process.

## Confirmed Strengths (No Action)

- The response correctly mirrors the supplied facts: room 319, two-night reservation, prior repair reported complete, guest-reported continuing leak, and compensation request.
- It neither promises, offers, nor authorizes compensation, and it does not claim management approval.
- Guest name, signatory, hotel name, dates, and contact details are bracketed placeholders rather than invented.
- The draft is consistently labeled as unsent and for management review, and Section 5 sets out practical pre-send checks.

## Decision

**Revision Required — Not Approved.**

The deliverable substantially meets the task, but R1 must be corrected so the "Confirmed Facts" section does not assert an event that was never supplied. The optional observation does not block approval.

## Re-Review Requirements

On resubmission, the QA Reviewer must verify:

1. R1 — "after returning" / "guest's return" is removed or replaced with supplied-fact wording in Sections 2 and 3.
2. The correction did not introduce new unsupported details.
3. All other previously passing checks remain satisfied.
