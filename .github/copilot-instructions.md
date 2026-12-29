# Repository instructions for GitHub Copilot

## Project context

ZERO QUOTA (НУЛЕВАЯ КВОТА) is an independent industrial strategy and colony-building game project. This repository currently contains foundational documentation, not an established game implementation.

## Source of truth

- Read `README.md`, then the matching role and agent instructions, `studio/WORKFLOW.md`, `studio/DECISION_POLICY.md`, relevant approved decisions and project documents, and the assigned task. Use GitHub Issues for task statuses and `DEVELOPMENT_ROADMAP.md` for roadmap-stage or initiative progress.
- Treat `decisions/approved/` and `OWNER_DECISIONS.md` as the index of approved owner decisions.
- `decisions/proposed/` and `OPEN_QUESTIONS.md` are not approved requirements.
- If sources conflict, do not silently choose one. Report the conflict and ask for direction.

## Constraints

- Do not invent or assert game mechanics, balance values, detailed story canon, programming language, platforms, schedule, or other unconfirmed facts. Owner decision A5 selects stable Godot 4.8; do not assume its exact patch.
- Do not silently override an approved decision. Propose a superseding decision and wait for explicit owner approval.
- Do not implement game code unless a task explicitly requests it and the needed technical choices are approved.
- Keep changes scoped to the task. Use Markdown for documentation and existing templates for tasks and decisions.
- Every task must identify its responsible specialist, status, and acceptance criteria. If missing, mark it unassigned/unknown and raise the gap.

## Collaboration

- Proposals require review; do not merge or self-approve.
- Preserve conflicting proposals and their rationale; escalate unresolved conflicts.
- Link work to its GitHub Issue and PR. Update the canonical documents when accepted, not merely when proposed.
- For research, distinguish sourced facts from interpretation and include links/provenance.

Consult `studio/WORKFLOW.md`, `studio/DECISION_POLICY.md`, and `studio/agent-instructions/` for the complete process.
