# Software factory workflow implementation plan

**Status** · The [starter template](../agents/software-factory.md) and
[packaged workflow](../../plugins/toolkit-workflows/skills/software-factory/SKILL.md) are implemented
in Toolkit Workflows 0.8.0. The pilots verified handoff resume in Claude Code and took a downstream
change through production-mode local release acceptance in Codex.

## Pilot results

| Pilot | Evidence | Handoff |
| --- | --- | --- |
| Toolkit skill sync | With an existing file as the target, `sync_skills.py --dry-run` returned success and apply returned error. The fix makes both return exit 1, explain the invalid destination, and preserve the file. The regression test covers both modes and the valid dry-run test still passes. | Ready for toolkit maintainer review. The test uses an isolated temporary target. The packaging change is local. |
| Toolkit distribution | The local 0.7.0 pilot synced the development profile into isolated `.agents/skills` and `.claude/skills` directories. The regression suite checks discovery layout and copies of the factory's three references. The repository verifier, unit suite, both bootstrap dry runs, skill-sync dry run, and packaged catalog check passed in that pilot checkout. | Synced files and their references were verified. Version `0.8.0` identifies the focused package separately from the cached pilot bundle. |
| Downstream change | A disposable clone of `nextjs-app-template` used a local brief and no project-check manifest. A probe of six source-directory links found two broken links at `41014a45` and zero at local pilot commit `c73ab5a6`. The commit changes only `docs/getting-started.md`. | Template maintainer is the review owner in the trial record. The original checkout and remote were untouched. Application build, deployment, and release were outside this docs-only pilot. |
| Claude Code resume | A fresh Claude Code session explicitly invoked the synced skill, read the handoff, matched HEAD, and independently found files in all six directories. It rejected a deliberately stale handoff and identified the checks to rerun. | Read-only resume verified through source review. |

### Codex release acceptance

Two fresh Codex desktop sessions used the installed `toolkit-workflows` 0.7.0 skills on an isolated
clone of `nextjs-app-template`. The first reproduced the placeholder navbar on base `41014a45`,
implemented shared Home and Example navigation, and left a reviewed handoff for clean candidate
`f56bba32ee52526956ac5ae3d3b9d1f31f9f4e75`. The second resumed from the handoff, confirmed the
candidate and its parent, rebuilt it, and applied `release-acceptance` to the production-mode
loopback preview. This completed the Codex path after an earlier nested CLI attempt hit a Windows
process-launch error.

On December 30, 2026 at 03:41 UTC, the preview served build `Tx59_nd6EBteGrcxSu8Lr` and passed all
six checks. Both `/` and `/example` returned HTTP 200 with expected content and accessible
navigation. The unknown route returned HTTP 404. The served build manifest matched the expected
build ID. Chrome at 1280 × 800 and 390 × 844 verified keyboard focus, Enter activation of Example,
and click navigation back to Home with zero uncaught page errors.

Lint and the production build passed. The template's `npm test` script executed zero tests.
The preview listener was stopped and checked, the candidate remained clean, and the run created
zero fixtures. Coverage was a Windows loopback deployment with browser viewport emulation. Hosted
CI, public deployment, physical devices, and production telemetry were outside this pilot.

The toolkit pilot led to the explicit before/after and checked-state fields in the handoff. A
downstream probe also caught an initial edit that matched no links, which is why the form separates
the checked behavior from the edit. The read-only host session distinguished its own observations
from the recorded command results. The downstream guide's separate `/public` link was outside the
six `/src` links covered by the brief and can be checked in follow-up work.

## Recommendation

The explicitly invoked `software-factory` skill in `toolkit-workflows` moves one change from intake to the next authorized milestone, route to the
relevant skills, and resume from durable evidence. It should work in a fresh agent session with
just an issue or local brief and a repository. Teams keep their own tracker, CI, review policy,
deployment process, and operational data. The same recipe can be followed manually.

The toolkit has specialists for most stages. The missing piece is a common handoff that tells the
next person or agent which requirement was verified against which revision, what remains open, and
who owns the next decision. The existing orchestrator coordinates workers within an assignment.
`project-check` executes reviewed commands. Neither needs to own the work queue or the release.

Example invocations for the packaged skill:

> Use `software-factory` for issue #42 and take it to review.

> Resume `software-factory` from PR #87. The release is authorized. Verify the staging deployment
> against the acceptance criteria in the issue.

## Current footing

- The baseline `.project-check.json` uses schema version 1. The workflow works with the project's
  documented checks and uses optional specialists when the host supplies them.
- The marketplace defines nine plugins. Development and full include `toolkit-workflows` and
  `engineering-skills`. Minimal installs only `marketplace-maintainer` and remains appropriate for
  maintaining the catalog. Full's external integrations are optional.
- CI already runs the project verifier and tests through `project-check` on Windows, macOS, and
  Linux. It uploads the JSON reports and separately dry-runs installation paths. Security CI has
  its own scanner coverage. Preserve both sources of evidence and inspect their actual results.
- Reviewed commands, CI, Git, and host controls own enforcement. The workflow runs without native
  hooks.

[Current project manifest](../../.project-check.json) · [Verification CI](../../.github/workflows/verify.yml)
· [Security CI](../../.github/workflows/security.yml)

## The workflow people would use

`Intake → Plan → Implement → Verify and review → Integrate → Accept → Learn`

| Stage | What the coordinator does | Evidence needed to advance |
| --- | --- | --- |
| Intake | Find the issue or brief. Check existing status and triage. Identify the user outcome, scope, owner, and risk. | One work reference and an observable outcome. Missing intent or ownership becomes an explicit blocker. |
| Plan | Record acceptance checks and recovery on the issue or PR. Route unknowns to research, design, or diagnosis. Use a spec and dependent tickets when the work genuinely needs them. | The proposed change and expected behavior can be checked. Elevated-risk work has owner agreement on the plan and recovery path. |
| Implement | Record the base revision and preserve unrelated edits. Use one worker by default. Use `orchestrate` only when the work splits cleanly and the host and authorization support delegation. | Focused diff or commits, plus the requirement each change satisfies. Worker evidence accompanies the result. |
| Verify and review | Run declared project checks and observe the feature or regression. Assess the fixed base and head against requirements and local standards. Route changed trust boundaries through `security-check`. | Checks and findings tied to a revision, coverage gaps called out, and review disposition recorded. Required failures or stale checks keep the stage open. |
| Integrate | Use the repository's approval and CI process. For GitHub, route authorized operations through `pr-closeout`. Recheck head and required approvals after edits. | Merged revision or a named owner and reason for the pending handoff. |
| Accept | For a deployment, check the served revision and behavior. For a package or toolkit install, check the artifact actually used by the consumer. When release is outside the task, record that boundary and the next owner. | Observed behavior tied to the deployed revision, installed artifact, or package version. Verify any owned fixture cleanup. |
| Learn | Revisit recurring failures, escaped defects, and the longest wait. Use `retro` to identify where the lesson belongs. Route real follow-ups back to intake. | An owned follow-up or a recorded decision. Validate a new guardrail with the triggering case and a valid case it should allow. |

Routine, reversible changes can use a short issue and project-standard review. Authentication,
permissions, production writes, migrations, public contracts, bootstrap, and publication changes
deserve an explicit plan and deeper verification when relevant to the project. The person who owns
the affected system decides whether the path needs extra approval. Merge, publish, deployment,
production writes, and external messages use the authorization already granted for those actions.

## One handoff, with clear evidence ownership

Keep the work record in the issue or user-selected local brief. Put diff review and source
integration in the PR or equivalent review system. Use the existing reports for detailed evidence.
The factory handoff is a short summary with links, embedded in one of those records. It should carry:

- **Intent** · Work reference, owner, checklist of observable outcomes, scope, risk and reason,
  and recovery path where applicable.
- **Current state** · Most recent completed milestone, next action, owner or blocker, and the scope
  of authorized work. Existing tracker labels still describe triage. Use the record to describe
  progress within an issue.
- **Source evidence** · Repository, base and tested head, dirty state when relevant, check scope,
  CI or report link, review disposition, and integration revision when available.
- **Acceptance evidence** · Environment or installed version and artifact identity, outcome evidence,
  remaining gaps, and cleanup results when relevant. Record `passed`, `failed`, `blocked`, or
  `untested` per applicable requirement. Mark genuinely inapplicable steps and give the reason.
- **Learning** · Longest observed wait, rework or escaped defect, and any follow-up issue and owner.

Reuse the existing [orchestration assignment and handoff](../../plugins/toolkit-workflows/skills/orchestrate/references/handoffs.md)
inside the implementation stage. On resume, reread the tracker, PR, and current repository state.
If the head moved, rerun affected checks and follow the project's review policy. Evidence from a
worker branch, prior head, or dirty checkout can guide debugging. Verify the final integrated state
before claiming it passes. The checked revision, merged revision, and deployed revision may differ.
Keep all three visible when they matter. Redact reports before sharing and keep machine paths and
raw logs outside Git. If CI artifacts expire, retain a short redacted summary on the review record.

## Where each toolkit element fits

### Owned workflows

| Existing element | Place in the factory | Proposed adjustment |
| --- | --- | --- |
| `find-docs`, `research-and-recommend` | Resolve library questions and compare options while planning. | Have the factory link the source and decision from the issue. Keep both specialist entry points. |
| `ui-design` when available | User-facing work from brief to browser evidence. | Reuse the approved direction and tested viewport states at review and acceptance. |
| `engineering-visuals`, `architecture-diagrams`, `engineering-diagrams`, `dependency-graphs`, `editable-diagrams` | Explain boundaries, flows, data, dependencies, and designs when those artifacts improve the decision. | Route through `engineering-visuals`. Link the existing editable source with the decision or review. |
| `orchestrate` | Bounded native workers and integration of parallel work. | Reuse its assignments, isolation, retry and fallback rules. Carry the work reference and acceptance outcomes into its existing handoff. |
| `project-check` | Reviewed command execution and source evidence. | Add one worked issue-to-report example. Prefer declared scopes when present. Preserve version 1 and the current CI path. |
| `security-check` | Review changed trust boundaries and inspect security findings. | Capture its coverage and dispositions by revision in the PR handoff. Keep the existing CI separate. |
| `pr-closeout` | GitHub review remediation, checks, and authorized merge. | Start from the existing PR and report the merged revision and remaining acceptance. Keep it independently callable. |
| `release-acceptance`, `toolkit-smoke-test` | Deployed behavior or real installed experience. | Reuse their reports. First explicit branch is deployment versus package/host installation. A repo with neither can complete at approved source integration. |

### Engineering skills

| Group | Existing skills and routing |
| --- | --- |
| Intake and skill discovery | Use `triage` with the project's tracker convention. `ask-matt` remains general skill discovery and can point at the factory when the user requests a change lifecycle. `setup-matt-pocock-skills` supports repository onboarding. |
| Requirements and decisions | Route ambiguity to `grill-with-docs`, `grilling`, or `grill-me` as appropriate. `to-spec` and `to-tickets` serve larger work. Use `to-questionnaire` for questions another owner must answer, `wayfinder` for multi-session decision mapping, and `loop-me` for designing a workflow itself. |
| Design and research | `domain-modeling`, `codebase-design`, `improve-codebase-architecture`, `research`, and `prototype` serve specific design or investigation needs. Preserve the project's domain docs and decision records. |
| Implementation and verification | `implement` and `implement-spec` do the build. Use `diagnosing-bugs` for regressions and `tdd` when behavioral coverage is needed. `setup-pre-commit` and `git-guardrails-claude-code` are project setup options. `migrate-to-shoehorn` and `setup-ts-deep-modules` stay task-specific. |
| Review, PR, and learning | Use `code-review` when its dispatch is supported and authorized, otherwise review intent and standards directly. `pr` prepares a PR and `pr-closeout` finishes it when authorized. Use `retro` to turn a repeated correction into a follow-up. |
| Coordination and handoff | Use `orchestrate` as the factory's parallel implementation route. Keep `chief-of-staff` for broader goals, `handoff` and `claude-handoff` for session transitions, and `wizard` for steps a person must perform. Keep a durable issue or PR reference when invoking them. |
| Writing and teaching | `writing-for-agents`, `writing-beats`, `writing-fragments`, `writing-shape`, `teach`, `scaffold-exercises`, and `wait-what` stay available for writing, teaching, or explaining a decision. They have no required stage. |

Keep the vendored skills and their upstream identity. If an upstream router needs a pointer after a
pilot shows a discovery problem, use the existing [overlay process](../../upstream/mattpocock-overlays.json).
An owned workflow reference is the first place to fix routing.

### Plugins, profiles, runners, and CI

| Existing element | Place in the factory |
| --- | --- |
| `engineering-skills`, `toolkit-workflows` | Ship complementary skills. Add the factory entry in `toolkit-workflows`; update both plugin manifests together when released. Development and full already select these packages. |
| `marketplace-maintainer`, `developer-mcps`, `portable-mcp-status` | Own toolkit package maintenance and catalog health. Use those workflows on toolkit changes and verify real discovery through smoke testing. Catalog status alone does not demonstrate host discovery. |
| `semantic-code` | Optional assistance with code navigation in the execution environment. Normal repository search is enough for the core path. |
| `github-integration`, managed GitHub integration, `gh` | Reuse one authorized tracker and PR route. GitHub is the first worked example. A local Markdown brief and the project's review system provide a second usable path. |
| `browser-diagnostics`, Browser Act, `error-monitoring`, `reverse-engineering` | Optional evidence sources for authorized browser checks, post-release observation, or specialized diagnosis. Use existing access where available. Keep onboarding independent of these integrations. |
| External Notion, data analytics, and product design tools | Optional project-selected interfaces for specs, operational evidence, or design work. Retain durable links to the existing records. |
| `bootstrap.sh`, `bootstrap.ps1`, `sync_skills.py`, `sync_mcps.py`, `export_inventory.py` | Distribute and check the installed workflow through existing profile and host boundaries. Use dry-runs and clean test destinations. Inventory and host settings stay local. |
| `verify.py`, `sync_catalog.py`, `provenance.py`, `update_upstreams.py` | Preserve manifest validity, distribution metadata, and licensed provenance through the existing maintainer process. Regenerate reviewed catalog assets when the package change calls for it. |
| `.github/workflows`, `tests`, `.project-check.json` | Continue to enforce the repository's mechanical requirements at the existing gateways. Evaluate any host hook adapters separately after the manual path works. |

## Implementation sequence

| Slice | Work | Exit criteria |
| --- | --- | --- |
| **1. Pilot the current template** | Use the [starter](../agents/software-factory.md) on a real, bounded toolkit issue when one is selected. Record the next owner and revision at each handoff. Repeat on an elevated-risk scenario in an owned test environment. | A fresh session can resume from the issue or PR alone. Required gaps and permission boundaries stay visible. Record bottleneck and rework observations. |
| **2. Package the entry point** | Add `plugins/toolkit-workflows/skills/software-factory/SKILL.md` and copyable references under that skill. Keep routine intake and resume in `SKILL.md`; put specialist routes and examples in references. Point README and the toolkit starter at the installed workflow. | It can start from a GitHub issue or local brief, route a routine and elevated change predictably, and produce the same handoff with or without optional integrations. |
| **3. Exercise end-to-end acceptance** | Run a clean development-profile install or sync and verify discovery in available hosts. Use the flow for an actual toolkit package change and a separately authorized downstream app change, ideally in staging. | Package evidence shows actual discovery for the intended version. App evidence shows an observable behavior at the deployed revision. Tool, host, and environment limitations surface as explicit gaps. |
| **4. Improve the slowest stage** | Compare time to verified outcome, longest wait, and repeat rework across the pilots. Review false alarms and time added by gates. Promote a repeated mechanical failure into a targeted check only after replay. | The chosen adjustment catches the failure or shortens the wait without silently reducing required coverage. If repeated manual routing still causes friction, consider automating that specific step with the existing runner or host controls. |

For slice 2, use the existing portable and Codex manifests, profile selection, and catalog maintenance
process. Keep the minimal profile focused on maintenance. Preserve current runner and skill behavior
for standalone callers. A new CLI, factory daemon, scheduler, policy DSL, and mandatory tracking
database each need a separately demonstrated requirement. The first release needs one entry point,
one reusable handoff, and two proven paths into projects.

## Acceptance scenarios for the packaged workflow

| Scenario | Expected behavior |
| --- | --- |
| Small change with a local brief and no optional tools | Completes the scoped work, executes existing checks, and produces a clear review handoff. |
| GitHub issue with ambiguous intent or an elevated-risk proposed change | Records the specific decision and owner before proceeding with dependent work. |
| Missing command, failed required check, or partially tested feature | Separately reports the missing evidence and leaves the applicable stage open. |
| New PR head arrives after a passing review, or a worker finishes before other work integrates | Rechecks current state and obtains applicable verification and review for the combined revision. |
| Merge authorization exists but deployment access or fixture-write authorization is missing | Completes authorized source work, captures any read-only evidence, and records the acceptance blocker. |
| Clean toolkit install and downstream staging deployment | Checks actual host discovery or public behavior against the relevant artifact and revision. Records owned fixture cleanup when applicable. |
| Regression escapes, followed by a fresh agent session | Resumes from issue and review evidence, identifies the stage that missed the case, and verifies the proposed guardrail catches it. |

Run the repository verifier, unit suite, both available bootstrap dry runs, and development skill-sync
dry run after implementation. Use existing cross-platform CI for the packaged change. Exercise both
manual and installed invocation on the hosts actually available and state the tested coverage.

## Adoption in another repository

1. Install or sync the development profile, or use the Markdown starter directly. Link the recipe
   from the project's agent or contributor guidance when the project adopts it.
2. Point it to one work source, the project's documented checks, and the review owner. Use an
   existing verification manifest or documented commands. Map deployment or package acceptance
   only if the project needs it.
3. Run one change to the review handoff. Then run a release or install on an authorized target.
   Use the same evidence fields so another person can pick up the work in a fresh session.

The toolkit itself is the package-distribution reference path. A downstream app supplies the
deployment path. That pair tests whether the workflow travels without requiring the downstream
project to adopt this repository's labels, marketplace layout, CI provider, or optional MCPs.

[Source case study](https://x.com/i/article/2134225140783210496)
