# Studio workflow

This workflow is the shared process for human contributors and external AI collaborators. The repository, GitHub Issues, and reviewed Git history are the project source of truth. Chat conversations are not authoritative project records.

## Work lifecycle

1. **Intake:** Create or update a GitHub Issue from the relevant template. Include objective, context, requirements, constraints, deliverables, acceptance criteria, status, and responsible specialist.
2. **Triage:** The Studio Director coordinates priority, ownership, dependencies, and scope. Unclear product intent goes to the owner as an open question.
3. **Plan:** Read the relevant approved decisions and documents. Record a proposal before work that would make or imply a significant design, technical, or production decision.
4. **Execute:** Work on a branch. Keep the issue status accurate and record material discoveries, blockers, and disagreements in the issue or a linked document.
5. **Review:** Open a pull request linked to the issue. Review against the acceptance criteria and approved decisions. The responsible specialist reviews their area. Add QA review for behavior or release-risk changes, Lead Developer review for technical implications, and other specialist review only when the change affects their discipline. Do not require every specialist to review every pull request.
6. **Accept:** Merge only after required reviews and approvals. For owner-level decisions, obtain explicit owner approval first. Update the canonical documents and status.
7. **Close:** Confirm acceptance criteria, link the resulting decision or artifact, and close the issue.

## Task statuses

For tasks in Issues and task records, use `Backlog`, `Ready`, `In progress`, `Blocked`, `In review`, and `Done`. In `DEVELOPMENT_ROADMAP.md`, `Not started`, `In progress`, `Blocked`, and `Done` describe roadmap stages and initiatives. Identify blockers and their owners. Do not use `Done` to mean merely drafted or proposed.

## AI collaboration

- Provide each agent a bounded task, responsible specialist, repository context, constraints, and expected deliverables.
- Agents must read current repository instructions and applicable approved decisions before proposing changes.
- Agents may draft proposals and documentation but cannot approve owner decisions, silently override decisions, or merge their own work.
- Keep useful outputs in repository files or GitHub Issues/PRs. Include sources and provenance when using external research or assets.
- When agents disagree, summarize each proposal, evidence, impact, and unresolved trade-off in the issue or `decisions/proposed/`; request owner direction instead of blending incompatible options.

## Traceability

Use issue references in branch/PR descriptions and link decision records from affected documentation. Git commits and reviewed pull requests are the audit trail; do not rely on private agent memory.
