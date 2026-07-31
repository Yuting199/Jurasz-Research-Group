# Microsoft Form specification — project information

## Form settings

- Title: `Jurasz Research Group — add or update a project`
- Responders: people in the organization only
- Record name: on
- One response per person: off
- Receipt: on
- File uploads: private organizational storage
- Branching: image metadata appears only when its corresponding image is added

## Questions

### 1. Request

1. **Action** — choice, required:
   `Create project`, `Update project`, `Add or update outputs`,
   `Replace key images`, `Change project status`, `Archive or hide project`.
2. **Stable project ID** — short text, required; lowercase hyphenated form, for
   example `european-energy-droughts`.

### 2. Core information

3. **Official project title** — short text, required.
4. **Acronym** — short text, optional.
5. **Status** — choice, required:
   `Planned`, `Active`, `Completed`, `Archived`.
6. **Start date** — date, optional.
7. **End date** — date, optional.
8. **One-sentence description** — short text, required; maximum 220 characters.
9. **Public summary** — long text, required; recommended 120–250 words.
10. **The problem** — long text, required.
11. **Our approach** — long text, required.
12. **Scientific contribution** — long text, optional.
13. **Practical relevance** — long text, optional.

### 3. People, funding and partners

14. **Project lead** — short text, required.
15. **Group members** — long text, optional; one approved name per line.
16. **Funder** — short text, optional.
17. **Grant or agreement number** — short text, optional.
18. **Project partners** — long text, optional; one approved public partner per
    line.
19. **Funding/partner publication confirmation** — checkbox, required when
    those fields are used:
    `These names and identifiers may be published publicly.`

### 4. Topics and outputs

20. **Research topics** — multiple choice:
    `Complementarity`, `Energy droughts`, `Climate variability`,
    `Hybrid systems`, `Hydropower & storage`, `Energy flexibility`,
    `Wind energy`, `Solar energy`, `Techno-economics`.
21. **Related publications** — long text, optional; one DOI per line.
22. **Project website** — short text, optional.
23. **Public data or code links** — long text, optional; one URL per line.
24. **Other public outputs** — long text, optional.

### 5. Key image 1

25. **Key image 1** — file upload, optional; one image, maximum 10 MB.
26. **Image 1 alt text** — short text, required when uploaded.
27. **Image 1 caption** — short text, required when uploaded.
28. **Image 1 credit/source** — short text, required when uploaded.
29. **Image 1 rights** — checkbox, required when uploaded:
    `I own this image or have permission to publish it on the group website.`

### 6. Key image 2

30. **Key image 2** — file upload, optional; one image, maximum 10 MB.
31. **Image 2 alt text** — short text, required when uploaded.
32. **Image 2 caption** — short text, required when uploaded.
33. **Image 2 credit/source** — short text, required when uploaded.
34. **Image 2 rights** — checkbox, required when uploaded; same wording as
    image 1.

### 7. Automatic publication

35. **Confidentiality confirmation** — required checkbox:
    `This submission contains no confidential, embargoed or personal data that
    should remain private.`
36. **Automatic-publication consent** — required checkbox; use the wording in
    `../automatic-publication.md`.
37. **Optional note for failed validation** — long text, optional.

## Confirmation message

`Your project update will be published automatically after technical
validation. If validation fails, you will receive a correction message. This is
not a preview or approval request.`
