# HotelOps One-Person Company

## Project Overview

HotelOps One-Person Company is a college project that simulates a small hotel operations company using a team of specialized AI agents. It demonstrates how one coordinator can route work to focused roles, collect draft deliverables, and arrange a quality review. The documents are planning proposals and drafts; they do not claim that hotel operations were carried out.

## Scenario

The scenario describes 18 rooms requiring housekeeping and staffing information listing 3 housekeepers. A guest in room 319 has a two-night reservation and reports that a toilet leak continued after a repair was reported complete. The guest requests compensation. Room statuses, occupancy, schedules, repair findings, hotel compensation policy, and management authorization were not supplied, so the project documents flag these as unknown rather than inventing them.

## Agent Team

- **Project Coordinator** (`agents/coordinator/`): The only user-facing agent. Breaks requests into task files, routes work, tracks status, gathers reviewed deliverables, and presents the result to the user.
- **Operations Manager** (`agents/operations_manager/`): Prepares daily hotel operations plans from supplied information and identifies priorities, coordination needs, and missing inputs.
- **Guest Relations Agent** (`agents/guest_relations/`): Summarizes guest concerns and drafts professional responses for review. It does not authorize compensation or send messages.
- **Housekeeping Agent** (`agents/housekeeping/`): Proposes fair room workloads and schedules, and identifies conflicts and missing information.
- **QA Reviewer** (`agents/qa_reviewer/`): Independently checks deliverables against task requirements, source facts, and applicable instructions; requests corrections when needed and rechecks revised work.

## Workflow

The Coordinator creates a separate task file for each responsibility in `tasks/pending/`, naming the assigned specialist, known facts, instructions, output location, acceptance criteria, and status. Specialists read their assigned task and role instructions, record progress in the task file, and save deliverables in the designated `outputs/` folder. QA review reports are saved in `reviews/`, and task files record status and deliverable locations.

The shared project files are the handoff and communication mechanism: agents read and update the same task and deliverable files rather than manually copying work between agents. The Coordinator gathers the outputs and review results for the final response. A human remains responsible for decisions and for reviewing materials before operational use.

## Quality Review and Revision

The QA Reviewer checks accuracy, completeness, consistency, and policy compliance. In this project, the first operations-plan review requested revisions, including clearer wording that six rooms per housekeeper was only an unverified baseline, an explicit request for room identifiers, and wording that did not imply all three housekeepers were available. The revised plan was reviewed again and approved against its task criteria.

The first guest-relations review requested removal of unsupported wording that implied the guest had returned, plus clarification of unverified internal follow-up commitments. The specialist revised the draft, added verification placeholders, and QA reviewed it again and approved its quality for management review. The draft remains unsent; its placeholders and details still require management verification. The housekeeping proposal passed its initial QA review, with non-blocking clarity observations recorded. QA approval assesses the documents against their tasks; it does not mean hotel actions occurred or authorize compensation.

## Single-Agent Baseline and Comparison

The same scenario was given to one AI in a separate session to create an independent single-agent baseline: [`baseline/single-agent-baseline.md`](baseline/single-agent-baseline.md). The comparison of that response with the multi-agent deliverables and review records is in [`docs/single-agent-vs-multi-agent-comparison.md`](docs/single-agent-vs-multi-agent-comparison.md). The comparison discusses differences in organization, detail, handling of unknowns, QA, and limitations; it does not claim measured performance or hotel outcomes.

## Project Structure

- `agents/` — role-specific `INSTRUCTIONS.md` files for the five agents.
- `tasks/pending/`, `tasks/in_progress/`, `tasks/completed/` — task records organized by status.
- `outputs/operations/`, `outputs/housekeeping/`, `outputs/guest_relations/` — specialist deliverables.
- `reviews/` — initial and follow-up QA reports.
- `baseline/` — the independent single-agent response.
- `docs/` — project analysis and comparison.
- `AGENTS.md` — repository contribution guidance; `.gitignore` excludes the local OpenCode installation and ZIP archive.

## AI Tools

The project used **Codex** and **OpenCode** as AI tools in preparing and organizing the project materials.
