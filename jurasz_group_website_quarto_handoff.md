# Handoff Brief: Quarto-Based Research Group Website for the Jurasz Research Group

**Project:** Research group website development  
**Intended next step:** Work with GPT/Codex to build the website repository  
**Recommended stack:** Quarto + Markdown/QMD + BibTeX + SCSS + static hosting  
**Prepared for:** Yuting and the Jurasz Research Group  
**Date:** 2026-07-04

---

## 1. Purpose of This Brief

This document summarizes the technical and strategic planning for building a research group website for the Jurasz Research Group at WUST.

The next GPT/Codex session should use this document as the project handoff. The goal is to implement a practical, maintainable, professional academic website with limited technical complexity.

The human maintainer, Yuting, has limited website development experience but has access to GPT Pro and Codex. Therefore, the project should prioritize simplicity, robustness, clear file structure, and good documentation over highly customized web engineering.

---

## 2. Group Context

The current team is relatively small:

- 1 Principal Investigator: Jakub Jurasz
- 2 postdoctoral researchers
- 5 PhD researchers

Because the group is small, the website should avoid over-engineering. It should not start as a database-backed system, WordPress site, complex CMS, Astro/React application, or interactive research platform.

The first version should be a static academic website that can be updated by editing text files and replacing assets.

---

## 3. Research Identity and Narrative

The website should communicate a coherent research identity around renewable energy variability, complementarity, storage, and resilient energy system design.

Possible high-level narrative:

> From weather variability to resilient energy-system decisions.

Alternative homepage-facing sentence:

> Designing resilient renewable energy systems across time, space and storage.

Suggested short research description:

> We study how renewable energy complementarity, energy droughts, hybrid-system design and long-duration storage shape reliable low-carbon energy systems.

### Main Research Themes

The group’s current and future website identity can be organized around:

1. Renewable energy complementarity
2. Energy droughts and climate variability
3. Hybrid energy system planning and operation
4. Long-duration energy storage
5. Weather-driven uncertainty
6. Resilient renewable energy system design

### Conceptual Foundation

The uploaded Jurasz et al. review paper on renewable energy complementarity provides useful framing. It discusses:

- temporal complementarity,
- spatial complementarity,
- spatio-temporal complementarity,
- complementarity metrics and indices,
- hybrid energy systems,
- reliability,
- storage needs,
- power system planning,
- energy management,
- water-energy-food nexus applications,
- and future research directions such as climate change and practical system applications.

The website should reflect this style: conceptually clear, methodologically structured, and application-oriented.

---

## 4. Main Recommendation

Use a **Quarto-first** approach.

Recommended first-version architecture:

```text
Quarto Website
├── QMD / Markdown content
├── SCSS styling
├── BibTeX publication file
├── Static images and files
├── Existing CV PDFs
├── GitHub repository
└── GitHub Pages or WUST static hosting
```

The website should be:

- static,
- fast,
- easy to back up,
- easy to deploy,
- publication-friendly,
- suitable for academic writing,
- and maintainable by a non-specialist with Codex support.

---

## 5. Why Quarto?

Quarto is appropriate because it is designed for academic and technical publishing. It supports websites, Markdown/QMD files, references, figures, equations, HTML output, and PDF output.

### Advantages

- Content is stored in simple text-based files.
- Suitable for academic writing and research communication.
- Strong support for citations, bibliographies, figures, equations, and technical content.
- Can generate HTML pages and PDF documents.
- Does not require a database.
- Does not require a backend server.
- Can be hosted cheaply or for free.
- Easier to maintain than Astro, Next.js, React, or WordPress for this use case.
- Content can later be migrated to another system if needed.
- Works well with GitHub and Codex-assisted development.

### Limitations

- Visual customization is possible but less flexible than a fully custom frontend framework.
- Editing is file-based rather than through a browser dashboard.
- One person still needs to serve as website editor.
- Advanced interactive visualizations should be postponed.
- Automatic publication synchronization should be postponed.
- Fully automated CV generation should be postponed until the website is stable.

### Conclusion

For a first website version, Quarto provides the best balance between professional output, low cost, academic compatibility, and manageable technical complexity.

---

## 6. What Not to Build in Version 1

Avoid these in the first version:

- Astro
- React
- Next.js
- Tailwind
- WordPress
- a CMS
- a database
- login system
- server-side code
- Google Scholar scraping
- live citation count scraping
- Zotero API automation
- complex publication filters
- interactive dashboards
- heavy animations
- full bilingual system
- eight separate personal websites
- automated CV generation for all members

These can be considered later only if the first static version is successful and the need is clear.

---

## 7. Website Scope for the MVP

The minimum viable website should contain these top-level sections:

```text
Home
Research
Projects & Impact
People
Publications
Join & Contact
```

Optional but not required:

```text
Updates
```

### MVP Features

The first public version should include:

- homepage with a clear research identity,
- four main research theme pages,
- project listing page,
- several project pages,
- people listing page,
- one profile page for each current member,
- publication page,
- Join & Contact page,
- existing CV PDFs linked from member profiles,
- responsive layout,
- basic search if easy to enable,
- simple academic visual identity,
- GitHub repository,
- deployment to GitHub Pages or WUST hosting.

---

## 8. Information Architecture

### 8.1 Home

The homepage should answer within a few seconds:

- Who is this group?
- What research problem does it address?
- Why does the work matter?
- What are the main research themes?
- Who is in the group?
- What are the latest outputs?
- How can visitors join or contact the group?

Suggested homepage sections:

1. Hero statement
2. Four research theme cards
3. Featured project or research question
4. Latest publications or updates
5. Team preview
6. Join/contact callout

Suggested hero text:

```text
Designing resilient renewable energy systems across time, space and storage.

We study how renewable energy complementarity, energy droughts,
hybrid-system design and long-duration storage shape reliable
low-carbon energy systems.
```

---

### 8.2 Research

Each research theme page should use a consistent structure:

```text
Research question
Why it matters
Methods
Current work
Representative outputs
Related people
Related projects
Related publications
```

Suggested research theme pages:

```text
Renewable Energy Complementarity
Energy Droughts and Climate Variability
Hybrid Energy System Planning and Operation
Long-Duration Energy Storage
```

Keep these pages concise and clear. They should be understandable to researchers, prospective students, collaborators, and funding partners.

---

### 8.3 Projects & Impact

The project section should show that the group’s research has practical relevance.

Each project page should answer:

```text
What problem does this project address?
Why does it matter?
What methods are used?
What are the main outputs or expected outputs?
What is the practical relevance?
Who is involved?
Which publications, data, code, or figures are related?
```

Recommended project page structure:

```text
Title
Short summary
Dates
Funding body
Partners
Problem
Approach
Key findings or expected contribution
Practical relevance
People
Related publications
Figure/photo with caption and permission status
```

Avoid vague impact language. Use concrete categories:

- scientific contribution,
- dataset/software,
- planning relevance,
- policy relevance,
- industrial/institutional collaboration,
- education and researcher training.

---

### 8.4 People

People page sections:

```text
Principal Investigator
Postdoctoral Researchers
PhD Researchers
Alumni
```

Each person card should include:

- photo,
- name,
- position,
- one-line research description,
- link to profile page.

The people listing page should be clean. Do not put full biographies or CV details on the listing page.

---

### 8.5 Individual Member Pages

Each current member should have a personal profile page within the group website.

Example URLs:

```text
/people/jakub-jurasz/
/people/yuting-cui/
/people/member-name/
```

Recommended page structure:

```text
Name
Position
Photo
Short biography
Research interests
Current research
Methods and tools
Selected projects
Selected publications
Professional links
CV PDF
```

For PhD researchers, optionally include:

```text
Expected graduation
Open to academic/industry opportunities
Research statement
Main methodological expertise
```

These pages should be useful for:

- academic networking,
- conference follow-up,
- peer communication,
- postdoc/job applications,
- industrial or policy collaboration.

Do not build separate websites for each member in the first version. Use member profile pages inside the central group website.

---

### 8.6 Publications

First version should use a manually maintained BibTeX file.

Recommended workflow:

```text
Zotero or another reference manager
        ↓ manual export
publications.bib
        ↓
Quarto publications page
```

Do not scrape Google Scholar.

Do not display citation counts unless they are manually maintained and approved.

Do not use real-time publication APIs in version 1.

Publication page requirements:

- clear chronological or grouped presentation,
- DOI links where available,
- selected/featured publications can be highlighted,
- full group publication list can be rendered from `publications.bib` or manually listed,
- member pages can include only selected publications in version 1.

Future automation can be added later after the site is stable.

---

### 8.7 Join & Contact

This page should be concrete and useful.

It should include:

```text
Current vacancies
Types of applications accepted
PhD / postdoc / visiting researcher / master thesis opportunities
Required academic background
Required application documents
Email subject format
Expected response policy
Official contact information
Office/lab location
WUST address
Collaboration message
```

Avoid generic wording such as “motivated students are welcome to contact us” unless it is accompanied by clear instructions.

---

## 9. Recommended Repository Structure

Recommended initial file structure:

```text
jurasz-research-group/
├── _quarto.yml
├── index.qmd
├── research/
│   ├── index.qmd
│   ├── complementarity.qmd
│   ├── energy-droughts.qmd
│   ├── hybrid-systems.qmd
│   └── long-duration-storage.qmd
├── people/
│   ├── index.qmd
│   ├── jakub-jurasz.qmd
│   ├── postdoc-name.qmd
│   ├── phd-name-1.qmd
│   └── alumni-name.qmd
├── projects/
│   ├── index.qmd
│   ├── project-name-1.qmd
│   └── project-name-2.qmd
├── updates/
│   ├── index.qmd
│   └── 2026-xx-new-publication.qmd
├── publications.qmd
├── publications.bib
├── join.qmd
├── styles.scss
├── assets/
│   ├── people/
│   ├── projects/
│   ├── figures/
│   └── logos/
├── cv/
│   ├── jakub-jurasz-cv.pdf
│   └── member-name-cv.pdf
├── README.md
└── AGENTS.md
```

Optional files can be added later, but the first implementation should remain simple.

---

## 10. Indicative Quarto Configuration

Codex should create and adjust `_quarto.yml`.

Indicative starting point:

```yaml
project:
  type: website
  output-dir: _site

website:
  title: "Jurasz Research Group"
  navbar:
    left:
      - text: "Research"
        href: research/index.qmd
      - text: "Projects & Impact"
        href: projects/index.qmd
      - text: "People"
        href: people/index.qmd
      - text: "Publications"
        href: publications.qmd
      - text: "Join & Contact"
        href: join.qmd
  page-footer:
    left: "© Jurasz Research Group"
    right: "Built with Quarto"

format:
  html:
    theme:
      - cosmo
      - styles.scss
    toc: true
    page-layout: full
```

This is only a starting point. Codex should refine it during implementation.

---

## 11. Visual Direction

The visual style should be:

```text
minimal
academic
modern
clean
highly readable
restrained
professional
```

### Recommended Design Principles

Use:

- warm off-white background,
- deep navy or dark gray text,
- restrained WUST red as an accent,
- generous whitespace,
- strong typographic hierarchy,
- consistent image ratios,
- simple cards,
- light borders,
- minimal shadows,
- research-native visuals.

Avoid:

- generic wind turbine stock photos,
- excessive gradients,
- excessive animation,
- crowded homepage,
- “corporate energy company” style,
- decorative icons without meaning,
- AI-generated landscapes as core research visuals.

### Suggested Visual Assets

Use visuals based on the group’s research, such as:

- wind/solar/hydro time series,
- energy drought heatmaps,
- resource complementarity diagrams,
- hybrid system schematic diagrams,
- storage duration/capacity diagrams,
- maps of project regions,
- Pareto fronts,
- dispatch curves,
- actual project or field photographs.

### Image Copyright Note

The uploaded Jurasz et al. review article is marked as CC BY-NC-ND. Do not crop, recolor, remix, or redesign its figures for the website unless permission is confirmed.

Prefer:

1. original figures created by the group,
2. newly designed conceptual diagrams,
3. group-owned project photos,
4. properly licensed visual assets.

---

## 12. Publication Workflow

### Version 1 Workflow

Use a simple manual workflow:

```text
1. Maintain publications in Zotero or another reference manager.
2. Export selected/full group bibliography as BibTeX.
3. Save it as publications.bib.
4. Render the publication page through Quarto.
5. Manually highlight selected papers on the homepage and member pages.
```

### Rules

Do:

- use DOI links,
- check author names,
- check journal names,
- check year and publication type,
- keep member pages focused on selected publications.

Do not:

- scrape Google Scholar,
- automatically display citation counts,
- rely on unstable APIs,
- include illegal PDF copies,
- link to publisher PDFs unless allowed.

### Future Workflow

Possible later automation:

```text
Zotero Group Library
        ↓
GitHub Action or Python script
        ↓
cleaned publications.json / publications.bib
        ↓
website publication list
```

This should not be part of the first build.

---

## 13. PDF Strategy

### First Version

Keep PDF handling simple:

- Upload existing member CVs as PDF files.
- Link them from individual profile pages.
- Use browser print/save-to-PDF if needed.
- Do not automatically generate all CVs at first.

### Future Version

Quarto can later be used to generate:

- member CVs,
- one-page researcher profiles,
- project factsheets,
- group brochure,
- annual report.

This should be considered a later phase, not a first-version requirement.

---

## 14. Hosting and Deployment

Preferred options:

1. WUST static hosting or official subdomain, if available.
2. GitHub Pages, if university hosting is not immediately available.

### Estimated Costs

Approximate first-version cost:

```text
Quarto software: €0
GitHub Pages hosting: €0
WUST static hosting: likely €0 if available
Optional domain: approximately €15–40/year
Professional photography: optional
Professional design review: optional
External development: optional
```

### Internal Time Estimate

Realistic internal effort:

```text
25–45 hours
3–5 calendar weeks
```

The main bottleneck will likely be content collection and review, not technical implementation.

---

## 15. Content Required from Each Member

Each member should provide a standardized content pack.

### Member Content Template

```text
Full name
Position
Professional photo
Short biography, 100–150 words
Research interests, 3–5 items
Current research, 100–200 words
Methods/tools/datasets/software expertise
Selected projects
Selected publications, 3–5 items
Email
ORCID
Google Scholar
LinkedIn or personal website
CV PDF
Expected graduation date, if applicable
Open to academic or industry opportunities, yes/no
Permission to publish this information
```

### Photo Requirements

Photos should be:

- high resolution,
- consistently cropped,
- preferably same aspect ratio,
- professional but natural,
- not conference snapshots,
- not mixed with casual selfies.

---

## 16. Information and Decisions Required from Jakub Jurasz

Jakub should provide or approve:

```text
Official research group name
Whether to use “Research Group” or “Lab”
One-sentence mission statement
Short group description
Main research themes and their order
Four to six flagship projects
Representative publications
Homepage featured project or output
Recruitment message
Collaboration message
Current or upcoming vacancies
Official contact details
Office/lab location
WUST affiliation and branding requirements
Domain/subdomain decision
English-only or bilingual decision
Image/figure permission decisions
Final approval workflow
Designated website editor
```

Recommended name option:

```text
Jurasz Research Group
```

Possible subtitle:

```text
Renewable Energy Complementarity, Resilience and Storage
```

---

## 17. Governance and Maintenance Model

Keep maintenance simple.

Recommended roles:

```text
PI:
  approves research positioning, recruitment text and major updates

Website editor:
  maintains repository, publishes updates, coordinates content

Backup editor:
  can update urgent information if main editor is unavailable

Each member:
  maintains personal profile accuracy

All members:
  review their own profile every six months
```

Recommended update rhythm:

```text
Publications: monthly or quarterly
Member profiles: every six months
Projects: when major milestones occur
Vacancies: immediately
Contact/location information: immediately
Homepage highlights: every 1–3 months
```

Avoid a website that looks active for two months and then becomes outdated.

---

## 18. Risk Assessment

### Main Risks

1. Scope creep  
   Trying to build too many advanced features at once.

2. Content delay  
   Members may not submit bios, photos, CVs or selected publications on time.

3. Inconsistent visual quality  
   Mixed photo styles and low-quality figures can weaken the website.

4. Over-automation  
   Zotero API, Google Scholar scraping and automatic CV generation may create unnecessary technical problems.

5. Unclear PI decisions  
   The project cannot move smoothly without decisions on name, themes, domain and approval process.

6. Image copyright  
   Paper figures and publisher materials may not be reusable or modifiable.

7. Maintenance gap  
   If no editor is assigned, the website may quickly become outdated.

### Mitigation

- Start with a small MVP.
- Use standardized templates.
- Avoid live APIs in version 1.
- Use original visuals where possible.
- Assign a website editor.
- Require PI approval at key milestones.
- Use GitHub version control.
- Run `quarto render` after every change.

---

## 19. Recommended AGENTS.md for Codex

Create an `AGENTS.md` file in the repository root with the following content.

```markdown
# Project goal

Build and maintain a static research group website for the Jurasz Research Group using Quarto.

# User context

The main human maintainer has limited website development experience. Prefer simple, robust and well-documented solutions over technically sophisticated ones.

# Technical constraints

- Use Quarto, QMD/Markdown, YAML, BibTeX and SCSS.
- Keep the website fully static.
- Do not introduce Astro, React, Next.js, Tailwind, a database, a CMS, server-side code or runtime APIs unless explicitly approved.
- Prefer built-in Quarto features before custom JavaScript.
- Do not scrape Google Scholar.
- Do not add a new dependency without explaining why it is necessary.
- Store editable research content in QMD, Markdown, YAML, BibTeX or simple static files.
- Existing CV PDFs should be linked directly in the first version.
- Publication automation should be postponed until after the MVP is stable.

# Website sections

The website should include:

- Home
- Research
- Projects & Impact
- People
- Publications
- Join & Contact

Optional:

- Updates

# Visual direction

- Minimal, academic and contemporary.
- Strong typography and generous whitespace.
- Restrained use of WUST red.
- Warm off-white background.
- Deep navy or dark gray text.
- Simple cards and light borders.
- Avoid generic stock photography.
- Prefer research-native visuals: maps, time series, energy drought heatmaps, complementarity diagrams, hybrid-system schematics and project photographs.
- Avoid decorative animation unless explicitly requested.

# Accessibility and usability

- Use semantic HTML where possible.
- Make the site responsive.
- Ensure images have alt text.
- Avoid low-contrast text.
- Avoid tiny font sizes.
- Ensure internal links work.
- Keep navigation simple.

# Verification

After every implementation task:

1. Run `quarto render`.
2. Fix all build errors.
3. Check internal links.
4. Check that new images have alt text.
5. Summarize changed files.
6. Report remaining uncertainty or risks.

# Working style

- Break work into small, reviewable steps.
- Do not rewrite the entire project unless requested.
- Do not make major architectural changes without asking.
- Prefer clear documentation over clever implementation.
```

---

## 20. Recommended Codex Workflow

Do not ask Codex to “build the whole website” in one task.

Use small, verifiable tasks.

### Task 1 — Planning Only

```text
Use Plan mode. Do not write code yet.

Read AGENTS.md and propose a minimal Quarto architecture for a research
group website with these sections:

Home, Research, Projects & Impact, People, Publications, Join & Contact.

The team has one PI, two postdocs and five PhD students.

The website must be static, responsive, easy for non-developers to
maintain, and deployable to GitHub Pages or WUST static hosting.

Explain:
1. file structure,
2. content templates,
3. navigation,
4. publication handling,
5. deployment,
6. implementation phases,
7. risks.

Do not add a CMS, JavaScript framework, database or API.
```

### Task 2 — Minimal Scaffold

```text
Implement only Phase 1 of the approved plan.

Create:
- the Quarto configuration,
- homepage,
- navigation,
- one example research page,
- one example person page,
- one example project page,
- people and project listing pages,
- a basic styles.scss file,
- a README with preview and build instructions.

Use placeholder content clearly marked as placeholder.

Run quarto render and fix all errors before finishing.
Do not implement publication automation yet.
```

### Task 3 — Visual Refinement

```text
Refine the visual system without changing the content architecture.

Requirements:
- contemporary academic appearance,
- restrained use of WUST red,
- warm off-white background,
- strong typographic hierarchy,
- generous whitespace,
- consistent image ratios,
- no gradients,
- no animation,
- no large shadows,
- readable at 375 px, 768 px and desktop widths.

Use SCSS only.
Run quarto render after the changes.
```

### Task 4 — Content Templates

```text
Create reusable content templates for:

1. person profile pages,
2. project pages,
3. research theme pages,
4. updates/news items.

Each template should include placeholder examples and comments explaining
what group members should provide.

Do not add new dependencies.
Run quarto render and fix all errors.
```

### Task 5 — Publications

```text
Add a publications page using publications.bib.

Requirements:
- simple academic presentation,
- DOI links where available,
- no Google Scholar scraping,
- no runtime API,
- no new dependency unless strictly necessary.

Add documentation explaining how a team member can export a new BibTeX
file from Zotero and update the website.

Run quarto render and fix all errors.
```

### Task 6 — Deployment

```text
Prepare the project for deployment to GitHub Pages.

Requirements:
- document local preview and render commands,
- add deployment instructions,
- add a simple GitHub Actions workflow only if appropriate,
- keep the site static,
- do not introduce external services.

Run quarto render before finishing.
```

### Task 7 — QA Review

```text
Review the project as if preparing for public launch.

Check:
- broken internal links,
- missing alt text,
- inconsistent headings,
- placeholder content,
- mobile readability,
- publication formatting,
- CV links,
- contact information placeholders,
- README accuracy,
- unnecessary dependencies.

Do not make large changes without listing them first.
```

---

## 21. Definition of Done for MVP

The first public version is ready when:

```text
[ ] The homepage clearly explains the group identity.
[ ] The main research themes are present and understandable.
[ ] Each current member has a profile page.
[ ] Each member has checked and approved their own page.
[ ] Jakub has approved the group name, mission and research themes.
[ ] Projects page includes at least 3–5 meaningful projects.
[ ] Publications page is available and not empty.
[ ] CV PDFs are linked where available.
[ ] Join & Contact page gives clear instructions.
[ ] Website works on desktop and mobile.
[ ] Images have alt text.
[ ] No obvious placeholder text remains.
[ ] `quarto render` completes successfully.
[ ] README explains how to update and deploy the site.
[ ] Hosting/deployment is working.
```

---

## 22. Suggested Implementation Timeline

### Week 1 — Decisions and Scaffold

- Confirm group name.
- Confirm navigation.
- Create repository.
- Add `AGENTS.md`.
- Build minimal Quarto scaffold.
- Create placeholder pages.

### Week 2 — Content Collection

- Send templates to members.
- Collect photos, bios, CVs and selected publications.
- Draft research theme pages.
- Draft project pages.

### Week 3 — Visual Refinement and Content Integration

- Improve SCSS design.
- Add member pages.
- Add project pages.
- Add publication page.
- Review mobile layout.

### Week 4 — PI Review and Revisions

- Jakub reviews homepage, research positioning, projects and Join page.
- Members review personal pages.
- Fix content and formatting.
- Prepare deployment.

### Week 5 — Launch

- Deploy to GitHub Pages or WUST hosting.
- Check links and SEO basics.
- Announce internally.
- Establish maintenance routine.

---

## 23. Future Enhancements After MVP

Only consider these after the first version is online and stable.

Possible phase-2 features:

```text
Zotero API synchronization
Automated publication filtering by member/topic
Automated CV generation with Quarto
Project factsheet PDFs
Group brochure PDF
Code & Data page
Interactive maps
Energy drought atlas
Bilingual English/Polish pages
Search optimization
Lightweight CMS connected to GitHub
Astro migration if stronger visual flexibility is truly needed
```

Avoid adding these before the MVP.

---

## 24. Key Strategic Decision

The central decision is:

> Build one maintainable Quarto-based research group website first, with individual member profile pages inside it, instead of building multiple personal websites or a complex custom platform.

This approach is realistic for a small team, compatible with Codex-assisted development, low-cost, stable, and appropriate for academic communication.

---

## 25. Optional Visual Summary

A 16:9 English infographic summarizing the proposal was generated in the previous session. It includes:

- Quarto-based MVP concept,
- website structure,
- inputs from members,
- decisions needed from Jakub,
- feasibility,
- time and cost,
- main trade-off.

File name from previous session:

```text
jurasz_quarto_website_proposal_16x9.png
```

Upload or attach this image in the next session if visual communication is useful.

---

## 26. First Message to Send in the Next GPT/Codex Session

Suggested opening message:

```text
We are building a Quarto-based static website for the Jurasz Research Group.
Please read the attached handoff brief first.

The main goal is to create a maintainable academic research group website with:
Home, Research, Projects & Impact, People, Publications, and Join & Contact.

The group has one PI, two postdocs and five PhD students.
The human maintainer has limited web development experience, so please avoid over-engineering.

Use Quarto, QMD/Markdown, BibTeX and SCSS.
Do not introduce Astro, React, Next.js, Tailwind, CMS, database, server-side code, or publication APIs unless explicitly approved.

First, use Plan mode and propose a minimal implementation plan.
Do not write code yet.
```

---

## 27. Final Reminder

The first website version should feel:

```text
clear
professional
academic
specific to the group
simple to maintain
ready to evolve later
```

The project should not aim to be technically impressive at first. It should aim to be credible, useful, and sustainable.
