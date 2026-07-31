# Power Automate outline — member profiles

## Trigger and private record

1. Trigger on a new response to the member Microsoft Form.
2. Retrieve response details and the recorded organizational identity.
3. Save the untouched response and upload references in a restricted
   SharePoint list/library for audit and correction.
4. Generate a submission ID.

## Normalize and validate

5. Map the response to `../schemas/person-submission.example.yml`.
6. Normalize the profile ID, whitespace, list fields, DOI values and URLs.
7. Apply the gates in `../automatic-publication.md`.
8. For an uploaded portrait or CV, verify extension, MIME type, size and the
   corresponding consent checkbox.

## Publish

9. Copy only publication-authorized files into a secure staging location.
10. Trigger a GitHub automation with the normalized payload and short-lived
    access to the staged files. Do not include raw SharePoint links in a public
    issue, log or repository file.
11. The GitHub automation creates/updates the member QMD and public assets,
    renders the complete site and commits only if rendering succeeds.
12. Send the submitter the deployed page URL and submission ID.

## Failure and removal

- On validation failure, store `needs_correction` and email the failed checks.
- On a verified hide request, remove the specified public content and assets
  without waiting for the other profile fields.
- Preserve the private audit record according to the institution's retention
  policy.

## Required connections

- Microsoft Forms
- SharePoint or OneDrive for Business
- Microsoft 365 email
- GitHub connection or a narrowly scoped GitHub App/token

Prefer a GitHub App or fine-grained token limited to this repository. Never put
the credential in a form, repository file or flow output.
