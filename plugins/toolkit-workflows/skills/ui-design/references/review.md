# UI review and evidence

Use the project's requirements and applicable accessibility target. WCAG 2.2 AA is a useful default
target when none is specified, not a statement of legal compliance. The W3C ARIA Authoring Practices
Guide can inform complex interaction patterns; native controls are often simpler. Check current
requirements and document any deviations or exclusions.

- Inspect desktop and narrow mobile viewports with representative content; note dimensions and states.
- Exercise the primary task and relevant errors, loading or empty states. Inspect keyboard order,
  activation, focus visibility and return, labels, contrast, zoom, and reduced motion as applicable.
- Check layout overflow and clipping, including long content. Inspect performance using available
  project tools when the change warrants it; motion, fonts, images, and client scripts have costs.
- Capture screenshots when useful, and record what was actually inspected. Automated accessibility
  tools and screenshots have incomplete coverage; report manual checks, unavailable checks, and
  remaining uncertainty separately. Neither constitutes a usability study or a conformance claim.
- Use existing browser integration and tests; avoid new dependencies for routine verification.
