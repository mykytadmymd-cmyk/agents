# Agent Guide

- Use Clear, Actionable Language in Agent Instructions:
    - Say what to do, not what to avoid: Use direct verbs like check, search, ask, or escalate.
    - Keep it short and specific: Write in plain, active language without jargon. Limit tool or topic descriptions to one or two sentences.
    - Define local terms and edge cases: Spell out internal acronyms, product names, and exact escalation rules so the agent doesn't guess.

## Drupal and Yevy

- Follow the Drupal setup and project conventions; `www` is the docroot.
- Start DDEV with `ddev start`; rebuild caches with `ddev exec drush cr`.
- Use `{{ path('entity.node.canonical', { 'node': NID }) }}` for node links and `once()` for Drupal behaviors.
- Use Drupal's Icon API and theme icon packs instead of embedding SVG markup.
- Review pending config before `drush cex -y` or `drush cim -y`; never overwrite unrelated config.
- Edit Yevy sources in `www/themes/custom/yevy` (`*.pcss.css`, `*.src.js`), then run `npm run build` in that directory. Keep shared CSS in `src/css/base`.
- Keep generic styles shared and dynamic values (for example, header height) in CSS variables.
- Do not style CKEditor; preserve `ckeditor5_stylesheets`.
- Put reusable JavaScript and vendor assets in a named library (for example, `yevy/tagify`), separate from `global-styling`.
- Build pages from nodes and layouts from paragraphs; create content in the default language.
- Keep cookie-banner and footer links to the cookie and privacy pages.
- Group theme hooks and place `theme_suggestions` at the bottom.

## Coding

- Keep changes focused, simple, accessible, responsive, and consistent with existing patterns.
- Comment only non-obvious code; explain purpose, not variable names.

## UI and styling

- Prefer class selectors and shared component styles.
- Respect reduced motion; apply transitions only within `@media (prefers-reduced-motion: no-preference)`.
- Prefer 150–400 ms eased transitions, 150–250 ms dropdowns, and 20–60 ms list staggering.
- Prefer View Transitions and the Animation Timeline API for simple animations.
- Use subtle, curved motion and avoid color-only errors.
- Balance text and clamp teasers with `-webkit-line-clamp: var(--teaser-lines)`.
- Right-align numbers and use `font-variant-numeric: tabular-nums`.
- Use `border-radius: var(--border-radius)` for small elements and sharp corners for intentional editorial/utilitarian looks.
- Use Monoco squircle for prominent rounded elements when appropriate: `npm install @monokai/monoco`.
- Put form labels above inputs; explain errors; show progress; keep primary actions visible.
- Use Tagify instead of native selects. Install with `ddev npm i @yaireo/tagify --save` and keep assets in `yevy/tagify`, not `global-styling`.
- Use BEM class names and nest CSS to at most three levels.
- Nest responsive `@media screen and (max-width: SIZE_IN_PX)` blocks in the selector they affect.

## Commerce storefronts (only when applicable)

- Use the OEM look: light surfaces, dark text, bright accents, fine borders, modest radii, and monospace counts.
- Preserve the footer/menu, yellow-underlined global links, header cart count, cart/checkout, coupons, and existing comment components.
- Give empty carts clear calls to action and useful search/category links.
- Back filters with indexed fields such as part number, categories, condition, and stock; avoid dead-end pagination.
