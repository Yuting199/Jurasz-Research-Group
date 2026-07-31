# Microsoft Form specification — member profile

## Form settings

- Title: `Jurasz Research Group — update your profile`
- Responders: people in the organization only
- Record name: on
- One response per person: off, because later updates must remain possible
- Receipt: on
- File uploads: private organizational storage
- Branching: show only the fields relevant to the selected action

## Questions

### 1. Request

1. **Action** — choice, required:
   `Create profile`, `Update profile`, `Replace portrait`, `Replace public CV`,
   `Hide profile or file`.
2. **Stable profile ID** — short text, required for all updates; format
   `given-family`, for example `yuting-cui`.
3. **What should be hidden?** — choice, shown only for hide requests:
   `Entire profile`, `Portrait`, `CV`, `Other public link`.

### 2. Identity and role

4. **Full name** — short text, required.
5. **Role** — choice, required:
   `Principal Investigator`, `Postdoctoral Researcher`, `PhD Researcher`,
   `Research Assistant`, `Visiting Researcher`, `Alumni`, `Other`.
6. **Display period** — short text, optional; example `2024–2028`.
7. **Affiliation** — short text, default
   `Wrocław University of Science and Technology`.
8. **Public email** — short text, optional.
9. **One-line research description** — short text, required; maximum 180
   characters.

### 3. Profile content

10. **Biography** — long text, optional; recommended 100–150 words, third person.
11. **Research interests** — long text, optional; one item per line.
12. **Methods and tools** — long text, optional; one item per line.
13. **Current research** — long text, optional.
14. **Education** — long text, optional.
15. **Selected publications** — long text, optional; one DOI per line, in the
    preferred display order.

### 4. Professional links

16. **ORCID URL** — short text, optional.
17. **Google Scholar URL** — short text, optional.
18. **ResearchGate URL** — short text, optional.
19. **Personal or institutional page** — short text, optional.
20. **GitHub or code profile** — short text, optional.

### 5. Portrait

21. **Portrait image** — file upload, optional; one file, image only, maximum
    10 MB.
22. **Portrait alt text** — short text, required when a portrait is uploaded;
    describe the person rather than the photographic style.
23. **Portrait credit/source** — short text, required when uploaded.
24. **Portrait rights** — checkbox, required when uploaded:
    `I own this image or have permission to publish it on the group website.`

### 6. Public CV

25. **Public CV** — file upload, optional; one PDF, maximum 10 MB.
26. **CV privacy confirmation** — checkbox, required when uploaded:
    `I have removed private or sensitive information and authorize public
    download of this PDF.`

### 7. Automatic publication

27. **Automatic-publication consent** — required checkbox; use the wording in
    `../automatic-publication.md`.
28. **Optional note for failed validation** — long text, optional.

## Confirmation message

`Your submission will be published automatically after technical validation.
If validation fails, you will receive a correction message. This is not a
preview or approval request.`
