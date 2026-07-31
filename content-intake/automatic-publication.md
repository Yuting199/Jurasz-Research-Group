# Automatic publication policy

## Lifecycle

```text
received → validating → publishable → committed → deployed
                    └→ needs_correction

verified removal request → hidden → committed → deployed
```

There is deliberately no `pending_review` state.

## Validation gates

Every submission must pass the following checks before it can change the public
site:

1. The institutional submitter identity is present.
2. The action, stable record ID and required fields are valid.
3. Email addresses, ORCID identifiers, DOI values and URLs have valid formats.
4. Controlled vocabulary values match the documented choices.
5. Uploaded files have the expected type and size.
6. A portrait or project image includes meaningful alt text, caption/credit
   where required, and an explicit rights confirmation.
7. A CV includes explicit confirmation that the submitter removed private or
   sensitive information and authorized public distribution.
8. The automatic-publication acknowledgement is checked.
9. The resulting QMD/YAML contains no private Microsoft storage URL.
10. `quarto render` succeeds and internal links resolve.

If a check fails, no public commit is made. Power Automate sends the submitter a
concise correction notice containing the submission ID and failed checks.

## File handling

- Raw uploads remain private in SharePoint/OneDrive.
- Only publication-authorized files are copied to the repository.
- Use deterministic public names such as
  `assets/people/<person-id>-portrait.<ext>` and
  `assets/projects/<project-id>-01.<ext>`.
- Strip image metadata before publication where practical.
- Never expose a SharePoint/OneDrive sharing URL as a substitute for copying an
  approved public asset.
- A project may publish at most two key images.

## Safety and recovery

- Each accepted submission produces one Git commit containing its submission ID.
- GitHub Actions renders the site before deployment.
- A failed build does not replace the current GitHub Pages deployment.
- A correction is a new submission and commit; history is not rewritten.
- A removal form must be available from the same collection page. Once the
  submitter's identity and record ownership match, set `public: false` and remove
  the public asset links immediately.

## Public-consent wording

Use this required checkbox immediately above the submit button:

> I confirm that I am authorized to submit this material, that the text and
> selected files may be published publicly on the Jurasz Research Group website,
> and that automatic publication may begin after technical validation succeeds.
