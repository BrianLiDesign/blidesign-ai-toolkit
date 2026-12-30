# Software factory starter template

A software factory is a repeatable way to turn a request into a verified change and use what
happens after release to improve the next change. Coding agents can write and revise code. The
project owner decides what matters, what evidence is sufficient, and who can approve release.

Use the project’s existing issue tracker as the work queue, the PR as the review record, and CI as
the enforcement point for required checks. For this toolkit, start with GitHub Issues and the
[existing triage labels](triage-labels.md). Projects using the toolkit can supply their own tools
and requirements. The workflow below is opt-in project guidance.

For agent use, sync the development or full profile and invoke `software-factory` explicitly.
Use the [packaged handoff form](../../plugins/toolkit-workflows/skills/software-factory/references/handoff.md)
when leaving a record for a later session. The steps below are also usable by hand.

## Run one change through the workflow

| Step | Action | Evidence to move on |
| --- | --- | --- |
| Intake | Pick one issue with an owner and an observable outcome. | Issue link, expected result, and risk. |
| Plan | Capture scope, acceptance checks, and the recovery path on the issue or PR. A small reversible change can use a few lines. | For elevated risk, the responsible owner reviews the plan before implementation. |
| Build | Give the agent one bounded task and the relevant repository instructions. | A focused diff that can be traced back to the issue. |
| Verify and review | Run the project’s approved checks with `project-check` where configured. Review intent, behavior, and the diff. Use `security-check` for changes to trust boundaries. | Check results tied to the revision, review findings resolved, and gaps recorded. |
| Merge and release | Use `pr-closeout` when authorized. Use `release-acceptance` for a deployed change and `toolkit-smoke-test` when the installed toolkit experience is what changed. | Required approvals and CI for the merged change, plus acceptance evidence for the actual deployment or installation when applicable. |
| Learn | Review any missed defect, repeated rework, or long wait. Put the follow-up in the same issue tracker. | An owned follow-up with a proposed fix, or a record that the existing check caught the problem. |

Routine work is bounded and easy to reverse, such as clarifying a README. Treat changes to published
plugin metadata, bootstrap behavior, permissions, production data, or deployment configuration as
elevated risk. Ask the responsible owner to review the relevant diff, required evidence, and recovery
path. Follow the project’s existing approval and branch rules. An agent review adds evidence. Required
human review and authorization still come from the project’s owners.

For a first pilot, use one routine issue and involve one reviewer. Record the time from issue
selection to verified completion, the longest wait, and any rework. After a few changes, fix the
most persistent source of delay or escaped defects. A check should have an owner and fail on a real
example of the problem. Track whether it catches the problem earlier before adding more process.

## Copy into an issue or PR

```markdown
## Change

- Issue and owner:
- User or maintainer outcome:
- Scope and boundaries:
- Risk (routine or elevated) and reason:

## Acceptance and recovery

- Expected behavior and how to observe it:
- Required checks and review owner:
- Release or install acceptance, if applicable:
- Recovery path or revert:

## Results

- Verified revision and evidence links:
- Checks passed, failed, blocked, or untested:
- Review and release status:
- Longest wait or rework:
- Follow-up issue and owner, if needed:
```

Start an agent session with this prompt, filling in the issue reference and scope:

> Use the software factory template for issue [link]. Read the repository instructions, confirm
> the acceptance criteria and risk, and implement the scoped change. Run the approved checks and
> report the exact revision, evidence, and any gaps. Stop at the review handoff for this pilot.

## Worked example for this toolkit

Suppose maintainers find a packaged workflow that appears in source but is missing after profile
sync. Take the existing issue, identify the affected profile, and define acceptance as discovering
the workflow at the expected path after syncing to a temporary directory. Because the fix could
change what downstream users install, ask a maintainer to review the scope and revert path.

Run the [repository verification checks](../../README.md#verify) and test sync into the temporary
directory. If installation behavior changed, use `toolkit-smoke-test` to check discovery on the
affected host. Attach the profile, revision, and observed result to the PR. If the existing tests
allowed the omission, reproduce it and extend the existing profile verification at the earliest
point that can reliably catch it. The next change then benefits from the same lesson.

The workflow is adapted from [How to Build a Software Factory in 2027](https://x.com/i/article/2134225140783210496).
