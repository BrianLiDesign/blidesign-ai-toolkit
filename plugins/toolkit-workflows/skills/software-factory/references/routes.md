# Specialist routes

Use specialists when they do work the change needs. If the host lacks a named skill, follow the
project's existing procedure and record what you verified and any missing capability.

| Situation | Route |
| --- | --- |
| Work is untriaged or underspecified | Use the local tracker conventions and `triage` where available. Clarify the specific acceptance decision. Use `grill-with-docs`, `to-spec`, or `to-tickets` for larger decisions and dependencies. |
| Plan needs external facts or a tradeoff | Use `find-docs` for current library documentation and `research-and-recommend` for a decision. Record the source and rationale. |
| Product or engineering design needs its own artifact | Use `ui-design` for a user interface and `engineering-visuals` for an engineering diagram. Link the brief and evidence on the existing work record. |
| Behavioral change or regression | Follow the project's implementation and test conventions. Use `diagnosing-bugs` or `tdd` when their methods fit. |
| Independent implementation tasks | Use `orchestrate` under the host's delegation rules. Reuse its worker handoff and verify the integrated state. |
| Review needs independent eyes | Use `code-review` when available and authorized, or hand the fixed diff and criteria to the project reviewer. |
| Runtime or shipped artifact changed | Use `release-acceptance` for the deployment, `toolkit-smoke-test` for toolkit hosts, or the project's package smoke tests. |
| A mistake repeated or escaped review | Use `retro` to choose an owned follow-up. Prefer the existing test, tool, docs, or project control closest to the failure. |
