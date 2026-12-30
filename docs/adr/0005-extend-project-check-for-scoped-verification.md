# ADR 0005: Extend project-check for scoped verification

## Status

Accepted.

## Decision

Keep portable verification in the packaged `project-check` runner. Add changed-file detection and
named scopes (`changed`, `task`, `full`) to that runner instead of introducing a new CLI or
`src/blitk` package. Existing schemaVersion 1 manifests keep working. schemaVersion 2 adds optional
scopes and changed-file checks that expand `{changed_files}` as argument-array entries, never
through a shell.

## Consequences

Manual verification, later native hooks, Git hooks, and CI can share one reviewed manifest and one
evidence format. A second command surface is deferred until usage shows the skill runner is not
enough.
