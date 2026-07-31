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
| Publications | `publications.qmd` and `publications.yml` |
| Recruitment/contact | `join.qmd` |
| Reusable page templates | `templates/` |
| Content intake specifications | `content-intake/` |
| Styling | `styles.scss` |

Copy an appropriate QMD file from `templates/` to add a new person, project or research theme. Then add that file to the corresponding `listing.contents` list in the section’s `index.qmd`.

## Publication workflow

1. Add or update the record in `publications.yml`.
2. Set `selected` or `latest` and the corresponding rank when appropriate.
3. Use only the controlled topic labels already present in the file.
4. Run `quarto render`.
5. Check author names, years, titles, journals and DOI links before publishing.

Do not scrape Google Scholar or add live citation counts.

## Member and project intake

The planned Microsoft Forms and Power Automate workflow is documented in
`content-intake/`. It uses automatic publication after machine validation; there
is no approval or preview queue. Raw form uploads and private Microsoft storage
links must never be committed to this public repository.

Until the Microsoft 365 flows are connected, member and project pages continue
to be maintained as QMD files. The example YAML files in
`content-intake/schemas/` define the future automation payloads; they are not
rendered by the website.

## GitHub Pages deployment

1. Create a GitHub repository and push this project to its `main` branch.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, select **GitHub Actions** as the source.
4. Edit `website.site-url` in `_quarto.yml` to match the final repository URL.
5. Push to `main`; the workflow in `.github/workflows/publish.yml` will render and publish the site.

Before public launch, remove all `PLACEHOLDER` text and use only rights-cleared,
approved photos and project images.
