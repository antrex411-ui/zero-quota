# Decision policy

## Authority

The project owner is the final approver for owner-level project decisions. The owner and any authorized delegates have not yet been identified; see [OPEN_QUESTIONS.md](../OPEN_QUESTIONS.md). Until authority is named, proposals remain proposals.

Specialists may make recommendations within an explicitly delegated task, but this does not grant authority to change an approved project direction. No AI agent can approve an owner-level decision.

## What requires a decision record

Record significant or lasting choices that affect game direction, design, story canon, visual direction, technical architecture, platforms, production commitments, or team policy. Small reversible implementation details may be recorded in the issue/PR when they do not change project direction.

## Approval path

1. Create a proposal from `templates/decision-proposal.md` in `decisions/proposed/` or a linked GitHub issue.
2. State context, options considered, recommendation, trade-offs, affected approved decisions, and who must approve.
3. Invite relevant specialists to review. Preserve conflicting proposals and their rationale.
4. Obtain explicit owner approval. Silence, an agent recommendation, a passing check, or a merged PR alone is not approval.
5. Move/copy the final record to `decisions/approved/`, add approval date and approver, index it in `OWNER_DECISIONS.md`, and update affected documents.

## Changing an approved decision

Do not edit an approved decision in place to make it appear it always said something else. Propose a superseding decision that links the prior record, explains why it should change, identifies downstream effects, and receives explicit approval. Preserve the original history.

## Conflicts and uncertainty

If a proposal conflicts with an approved decision, stop the conflicting work and ask for an explicit decision. If two proposals conflict, document both and defer resolution to the owner. Mark unknown facts as open questions; never fill gaps by inventing game mechanics, numerical parameters, or technical selections.
