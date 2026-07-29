# Jurasz Research Group website

Static academic website for the Jurasz Research Group, built with [Quarto](https://quarto.org/).

## Requirements

- Quarto 1.10 or later
- Git (for version control and GitHub Pages deployment)

The site has no Node, Python, R or database dependency.

## Preview locally

From the repository root:

```powershell
quarto preview
```

If Quarto has not yet been added to `PATH`, use:

```powershell
& 'D:\quarto\bin\quarto.exe' preview
```

Open the local URL shown in the terminal. Stop preview with `Ctrl+C`.

## Render the production site

```powershell
quarto render
```

The generated static site is written to `_site/`. Do not edit that directory manually.

## Updating content

| Content | Location |
|---|---|
| Homepage | `index.qmd` |
| Research themes | `research/` |
| Projects | `projects/` |
| People | `people/` |
| Publications | `publications.qmd` and `publications.bib` |
| Recruitment/contact | `join.qmd` |
| Reusable page templates | `templates/` |
| Styling | `styles.scss` |

Copy an appropriate QMD file from `templates/` to add a new person, project or research theme. Then add that file to the corresponding `listing.contents` list in the section’s `index.qmd`.

## Publication workflow

1. Maintain references in Zotero.
2. Export the reviewed group library or collection as BibTeX.
3. Replace `publications.bib`.
4. Run `quarto render`.
5. Check author names, years, titles, journals and DOI links before publishing.

Do not scrape Google Scholar or add live citation counts.

## GitHub Pages deployment

1. Create a GitHub repository and push this project to its `main` branch.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, select **GitHub Actions** as the source.
4. Edit `website.site-url` in `_quarto.yml` to match the final repository URL.
5. Push to `main`; the workflow in `.github/workflows/publish.yml` will render and publish the site.

Before public launch, remove all `PLACEHOLDER` text and replace the monogram portrait with rights-cleared, approved photos.
