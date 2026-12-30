# UI design workflow pilot

## Scope

On 2026-12-19, the workflow author applied the new `ui-design` instructions to an isolated,
fictional community home-repair information page. The audience was residents looking for help; the
primary action was to find out how the fictional process works. No real service, form, or data was
used. The existing stack was a single local HTML file with CSS; no UI library was installed.

Two options used the same content: A placed the hero and explanatory panel side by side on desktop,
with three columns for steps; B stacked the hero in a tinted panel and used a vertical list. A query
parameter selected B. This was a small workflow exercise, not an independent agent evaluation or a
controlled comparison with the previous prototype workflow. The existing prototype skill was read,
but its full variant switcher and branch-capture process were not run for this temporary fixture.

## Observations

- In Chrome, A and B rendered at 1440 x 900 and 375 x 812. Document width equaled viewport width
  for both variants at both sizes. A desktop and both mobile screenshots were visually inspected;
  the B desktop screenshot was captured but not visually inspected.
- The first Tab focused the first navigation link on A at the mobile viewport. On B, clicking the
  primary action navigated to `#steps`, and the steps were visible. Full keyboard navigation, focus
  visibility, zoom, contrast, screen-reader behavior, and other browsers were not assessed.
- Reduced-motion emulation was enabled for the mobile checks; the fixture has no animation. No
  accessibility audit, performance measurement, usability study, or real request flow was performed.
- The author preferred A's desktop hierarchy; no user selected or approved a direction. On mobile,
  both layouts were legible in the inspected screenshots, while B required more vertical space.

The exercise supports that the workflow can use a project-native stack, produce alternatives, and
record concrete browser evidence and gaps. It does not establish that the workflow improves design
quality, time to revise, accessibility conformance, or cross-host behavior. A future independent
evaluation should use a realistic existing application, compare against the previous workflow, and
include a representative user task. Temporary fixture and screenshots are local test artifacts,
not shipped components or production evidence.
