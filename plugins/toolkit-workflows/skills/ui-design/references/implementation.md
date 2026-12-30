# Implementation choices

Keep existing project conventions unless the user authorizes a change. Separate site framework,
interaction primitives, styled components, tokens, and optional effects: these solve different
problems. Select for component coverage, accessibility, compatibility, maintenance, and license;
check current documentation and versions rather than assuming a library's defaults are stable.

For a new custom React project, shadcn/ui with a suitable primitive such as Base UI is one candidate
when editable component source and customization are valuable. React Aria is a candidate when its
accessibility and internationalization capabilities fit complex interactions. A full styled library
may be more practical for an application needing broad component coverage. None is a mandatory
dependency or a guarantee of accessibility. The cost of copied code includes tracking its origin,
reviewing upstream fixes, and maintaining local modifications.

Name shared tokens by purpose, such as text, surface, and spacing roles; map them into the project's
existing CSS or theming mechanism. Keep usage examples and relevant states close to components. Avoid
creating a large cross-project package or registry until actual reuse justifies ownership and updates.
Review the specific license and asset terms before copying or redistributing, retain required notices,
and apply the repository's provenance rules. Animation should serve the task and support reduced motion.
