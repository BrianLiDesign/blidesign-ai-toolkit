# Adoption and resume examples

## Toolkit issue

For a profile-sync defect, identify the profile and reproduce the failure in a temporary destination.
Run the repository verifier and relevant regression checks. If reviewing only source, hand off the
diff and evidence. If validating local distribution, sync to a clean temporary skill directory and
check the actual copied skill and its references. Verify application discovery separately when the
host is available. Record the observed boundary in the handoff.

## Project with a local brief

Keep one Markdown brief describing the outcome and the check that will demonstrate it. Ask the
agent to use `software-factory` through review. Use the project's approved commands even if it has
no `.project-check.json`. For a docs-only change, verify the exact documentation contract, such as
links resolving, and record which application checks are outside scope. A finish at source review
can be useful even when staging or production access is unavailable.

## Resume

Give a new session the brief or PR and the target milestone. The session should recover the owner,
current revision and checked state, evidence gaps, and next action from that record. For example, if
the previous handoff verified revision A but the current PR head is B, record A's results as stale
for B and rerun the affected checks before continuing. Use the project's rules for renewed approval.
