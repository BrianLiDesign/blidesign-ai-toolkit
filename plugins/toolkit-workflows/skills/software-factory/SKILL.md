---
name: software-factory
description: Run or resume a software change from intake through verification, review, release, and follow-up.
disable-model-invocation: true
---

# Software factory

Work on one issue or local brief through the user's requested milestone. Keep a single resumable
[handoff](references/handoff.md) in the issue, PR, or local brief. Inspect local guidance and the
current Git state. Use the project's existing review process, test commands, and authorizations.
If the user supplies no milestone, finish at the review handoff. A resume request reopens at the
first unfinished authorized step. Verify the current revision and recorded approvals before using
earlier results. Record any stale evidence and recheck the affected outcomes.

1. **Intake and plan.** Confirm the work reference, owner, observable outcome, scope, and risk.
   For a routine reversible change, record a short plan and how to check it. For changes to public
   contracts, credentials or permissions, production data, deployment, or installation behavior,
   capture the affected systems, recovery path, and owner decision required by project policy.
   Ask only for unresolved decisions that block progress. Use the [routing guide](references/routes.md)
   when research, design, or a larger plan is needed.
2. **Implement.** Record the base revision. Preserve unrelated edits and match the planned scope.
   For a defect, capture the failing behavior before changing it when feasible. Use one worker by
   default. Use `orchestrate` for independent work only when delegation is authorized and supported.
3. **Verify and review.** Check observable behavior and run the approved project gates. Use
   `project-check` with the reviewed manifest if present. Otherwise use the project's approved
   commands directly and record equivalent evidence. Review the actual diff against acceptance and
   repository standards. Use `security-check` for changed trust boundaries. Record what ran,
   the checked revision and dirty state, failures, and coverage gaps. A worker result, old head,
   or check run against a dirty checkout needs revalidation for claims about the integrated revision.
4. **Integrate and accept.** At the review milestone, return the diff and evidence to the review
   owner. Continue with authorized merge, publication, deployment, or fixture writes only within
   the requested scope and project rules. Use `pr-closeout` for GitHub, `release-acceptance` for
   deployed behavior, and `toolkit-smoke-test` for installed toolkit behavior. Bind acceptance to
   the actual deployed or installed artifact. Record cleanup when fixtures were created.
5. **Learn.** Record observed wait or rework and any repeated failure. Link an owned follow-up
   where the project tracks work, or leave a proposed follow-up in the handoff when tracker writes
   are outside scope. If adding a guardrail, show it catches the triggering case and permits a
   legitimate case.

Finish with the milestone reached, current work state, evidence, remaining gaps, and next owner.
Label unavailable checks or approvals as blocked and out-of-scope steps as such. Use the
[adoption examples](references/examples.md) for first runs or a handoff rehearsal.
