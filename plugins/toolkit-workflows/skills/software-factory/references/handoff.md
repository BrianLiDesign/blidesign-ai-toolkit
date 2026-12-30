# Factory handoff

Copy this form into the project's existing work record. For a local pilot, use a Markdown brief
and keep evidence files outside the checkout. Link existing records and use brief redacted summaries
for evidence that expires. On resume, inspect the source record and live repository or deployment
state before taking the next action. Refresh results if their target revision or environment changed.

```markdown
## Work

- Reference and owner:
- Outcome and acceptance criteria:
- Scope and risk (reason):
- Recovery path and applicable approvals:
- Requested milestone:

## Evidence

- Base revision and checked revision (dirty or clean):
- Before and after behavior, when relevant:
- Project commands or CI and outcomes:
- Review and integration (findings, approval, merge revision):
- Deployment or installation (revision or artifact, observed behavior, fixture cleanup):

## Handoff

- Milestone reached and current state:
- Remaining gaps (failed, blocked, untested, or out of scope):
- Next action and owner:
- Wait or rework observed and any follow-up:
```

Capture paths and identifiers at the specificity the next person needs. Use relative paths in shared
records. When no manifest exists, evidence includes the approved command and observed outcome. For
missing tools or access, record what is missing and which acceptance claim it affects. If working
tree contents were tested, identify the checked state as the base SHA plus the working diff, or use
an existing runner fingerprint. Record a tested commit as clean only when it actually was clean.
