---
name: ui-design
description: Design or improve a website or application interface with a portable brief, distinct visual directions, project-native components, and browser verification. Use for UI design and implementation, not engineering diagrams.
---

# UI design

Design for the audience and task, then implement within the requested scope. Scale the workflow to
the change: a small UI fix rarely needs multiple concepts or a saved brief. Respect the user's
chosen stack, visual direction, existing design system, and requested deliverable.

## Understand and direct

Inspect the relevant pages, styles, components, content, project instructions, and available preview
or browser tools. Read `DESIGN.md` at the project root or at a location named by the project
instructions, when present. Use its relevant layout, token, component, and interaction rules to
guide design and implementation. If the file is absent, use the project's existing conventions.
When asked to create one, adapt the [DESIGN.md example](references/DESIGN.md) to the project.

Identify the primary task, audience, constraints, and important states. Use real
or representative content, including long labels. Ask only when a missing decision would materially
change the result; otherwise state assumptions. Use [the brief](references/brief.md) when a design
needs shared direction or a durable handoff; save it only when appropriate to the project and task.

When visual direction is open, identify a few relevant references and explain what to learn from
each: hierarchy, layout, typography, interaction, or mood. Respect source rights; a reference is not
permission to copy assets, branding, or source. For unfamiliar choices, use research-and-recommend
and find-docs when available. Do not add a framework, library, hosted generator, or browser server
merely to run this workflow.

## Explore and implement

When comparing directions will help, propose two or three materially different compositions with
the same representative content. Distinguish hierarchy and layout, not just color. Use the existing
prototype skill for runnable alternatives if available and appropriate; otherwise use an isolated,
clearly temporary, reversible prototype in the project's conventions. Do not call an unreviewed
prototype production-ready. If the user already chose a direction or requested a small change,
proceed directly. Keep real writes and deployment within the user's authorization.

Build the chosen direction in the existing stack. Reuse project components and semantic tokens;
extract shared pieces only where repetition warrants it. Prefer native HTML and established
interaction primitives for complex controls. Preserve meaningful content, responsive behavior,
keyboard access, and visible focus. Record source and applicable license notices for copied code or
assets; follow the project's provenance rules. Read [implementation guidance](references/implementation.md)
when selecting components or creating a reusable design system.

## Verify and deliver

Run the relevant project checks. Inspect the actual page in an available browser at a desktop and a
narrow mobile viewport, including the primary task and relevant states. Check overflow, text wrapping,
keyboard and focus behavior, labels, contrast, reduced motion, and errors as applicable. Use automated
accessibility and visual checks where available, but do not equate them with full conformance or
usability. Apply any relevant checks from the project's `DESIGN.md` during review.
See [review guidance](references/review.md) for evidence and limitations.

If a browser, representative content, or a check is unavailable, do the feasible checks and report
exactly what remains unverified; screenshots alone are not interaction evidence. Record the chosen
direction and why when it matters to a handoff. Report changed files or deliverable, checks and
observations, and material gaps. Do not claim a user selected a direction or validated usability
without evidence. For a deployed release, use release-acceptance when available and in scope.
