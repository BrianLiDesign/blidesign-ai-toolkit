# Design

Copy this example to the project root as `DESIGN.md`. Replace the example rules with decisions
that fit your project. Link to the actual token definitions, shared components, and a representative
page. Remove this paragraph from the project copy.

## Direction

- Make the page title and primary action easy to find. Keep supporting actions visually quieter.

## Layout and components

- Use the shared page container and existing layout primitives. Stack side-by-side content when
  headings, controls, or values start to crowd, keeping the reading order intact.
- Use the project's semantic tokens for color, type, spacing, and radius. Keep spacing within a
  group smaller than the gap between groups.
- Reuse shared components for buttons, fields, and feedback. Follow their existing focus, error,
  and disabled states.

## Review

- Render the page at desktop and narrow mobile widths with realistic content, including long
  labels. Check alignment, hierarchy, wrapping, and overflow.
- Complete the main task with a keyboard. Check focus order and visibility, and exercise any
  relevant empty, loading, and error states. Capture screenshots when useful for visual review.
