# Verification manifest and evidence

The bundled runner requires Python 3.10 or later and no third-party packages. It can be invoked from
any directory after the skill is copied to a harness. `{python}` resolves to the current interpreter.
Its default action is discovery; execution requires `--run` and an explicit manifest.

SchemaVersion 1 remains valid for full `--run` execution. SchemaVersion 2 may add `scopes`,
`appliesTo`, and `changedFiles`. Use `--run --scope changed|task|full` to select a declared list
of check IDs. The changed and task scopes report results for their selected checks. The full
scope retains the manifest's required checks and categories. `--run` alone runs the entire manifest.

A check with `changedFiles: true` requires an `appliesTo` list. Patterns match project-relative
paths case-sensitively. Wildcards can span directory separators, and a leading `**/` also accepts a
match at the project root. Git supplies the union of staged, unstaged, and untracked paths. Commands
read the working tree, including edits already present when the run starts.

Use `{changed_files}` as an argv entry after the executable to expand matching existing file paths
relative to the check's `cwd`. The expansion uses separate arguments without a shell. Deleted files
remain in `changedFiles` evidence and are omitted from argv. A changed-file check is `skipped` when
Git reports no runnable match. If Git cannot determine the changed files, execution errors before
running the selected changed-file checks.

Example project-owned `.project-check.json`:

```json
{
  "schemaVersion": 1,
  "requiredCategories": ["test", "lint"],
  "checks": [
    {
      "id": "tests",
      "category": "test",
      "argv": ["{python}", "-m", "unittest", "discover", "-s", "tests", "-v"],
      "timeoutSeconds": 120
    },
    {
      "id": "lint",
      "category": "lint",
      "argv": ["npm", "run", "lint"],
      "cwd": "frontend",
      "timeoutSeconds": 60
    }
  ]
}
```

Use actual documented project commands. Supported categories are `build`, `lint`, `typecheck`,
`test`, `security`, and `acceptance`. Checks require unique IDs and an argument list. Optional
`required: false` allows an unselected check to remain unrun without blocking completeness, but any
executed failure still fails the run. The default timeout is 120 seconds, with a maximum of 86400.
`requiredCategories` defaults to `test`; an empty check list cannot satisfy it. All paths in the
manifest must resolve within the project. Shell command strings and unknown fields are rejected.

Example schemaVersion 2 scoped manifest:

```json
{
  "schemaVersion": 2,
  "requiredCategories": ["lint", "test"],
  "checks": [
    {
      "id": "lint-changed",
      "category": "lint",
      "argv": ["{python}", "-m", "compileall", "-q", "{changed_files}"],
      "appliesTo": ["**/*.py"],
      "changedFiles": true,
      "timeoutSeconds": 30
    },
    {
      "id": "tests",
      "category": "test",
      "argv": ["{python}", "-m", "unittest", "discover", "-s", "tests", "-v"],
      "timeoutSeconds": 180
    }
  ],
  "scopes": {
    "changed": ["lint-changed"],
    "task": ["tests"],
    "full": ["lint-changed", "tests"]
  }
}
```

The runner does not infer success criteria from prose or automatically execute package scripts.
Discovery lists candidate commands and sources for review. Missing package-manager evidence leaves
the candidate command unresolved. It does not install dependencies or retry failed tests.

Execution uses argument arrays without an implicit shell. On Windows, npm/pnpm/yarn shims are
translated to their installed Node entrypoints. Other shell scripts need an explicit interpreter,
for example PowerShell with a script file, in the reviewed manifest.

Exit codes: `0` for a passed execution or successful discovery; `1` for an executed check failure,
timeout, or launch error; `2` for an invalid request or incomplete execution. Read `mode` and
`status` in the JSON report: discovery has no execution verdict. Invalid plans are rejected before
any check executes. Focused selections report required unselected checks as `not_run`.

Reports contain UTC time, commit, dirty state, and source fingerprints before/after, check arguments, working directory,
duration, exit code, and bounded stdout/stderr tails. Output is limited to 32 KiB per stream and
marked when truncated. The runner masks common token patterns and values of environment variables
with credential-like names; `--redact-env NAME` adds a variable. Keep credentials in environment
variables, not arguments. Redaction is best-effort; do not publish unreviewed output or raw traces.

Store reports outside the project, for example under the operating system's temporary directory or
a private evidence directory. Commands run with the caller's filesystem, network, and account
permissions. This runner is not a sandbox; timeouts attempt process-tree termination. Commands that
launch detached services or retain inherited output pipes need their own explicit cleanup.
