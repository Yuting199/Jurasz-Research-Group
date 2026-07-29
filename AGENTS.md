# Jurasz Research Group website

## Goal

Build and maintain a polished, static academic website for the Jurasz Research Group.

## Technical constraints

- Use Quarto, QMD/Markdown, YAML, BibTeX and SCSS.
- Keep the website fully static and deployable to GitHub Pages.
- Prefer Quarto features before custom JavaScript.
- Do not add React, Next.js, Astro, Tailwind, a CMS, database, server-side code or runtime APIs without explicit approval.
- Do not scrape Google Scholar or show live citation counts.
- Keep research content editable in QMD, YAML or BibTeX.

## Content integrity

- Do not invent people, roles, grants, project partners, contact details, funding, publication records or research findings.
- Mark unapproved material as `PLACEHOLDER — replace before publication`.
- Use only rights-cleared visual material. Do not reuse or alter journal figures without explicit permission.

## Visual direction

- Editorial scientific: warm off-white, deep ink blue, restrained WUST-red accent.
- Strong typographic hierarchy, generous whitespace, thin borders and research-native visuals.
- Avoid gradients, large shadows, generic stock imagery and decorative animation.

## Verification

After website changes:

1. Run `quarto render`.
2. Fix rendering errors and broken internal links.
3. Confirm new images have meaningful alt text.
4. Check desktop and mobile layouts in Chrome.
5. Report changed files and remaining content placeholders.

