# Power Automate outline — projects

## Trigger and private record

1. Trigger on a new response to the project Microsoft Form.
2. Retrieve response details and the recorded organizational identity.
3. Save the untouched response and upload references in restricted
   SharePoint/OneDrive storage.
4. Generate a submission ID.

## Normalize and validate

5. Map the response to `../schemas/project-submission.example.yml`.
6. Normalize the project ID, dates, lists, DOI values and URLs.
7. Apply the gates in `../automatic-publication.md`.
8. Accept zero, one or two images only. For each image, require its own alt text,
   caption, credit/source and rights confirmation.
9. Verify that people, funders and partners are explicitly approved for public
   display.

## Publish

10. Copy authorized images to staging with deterministic names:
    `<project-id>-01.<ext>` and `<project-id>-02.<ext>`.
11. Trigger GitHub with the normalized payload and staged assets, without
    exposing private Microsoft storage links.
12. The GitHub automation creates/updates the project QMD, copies assets,
    renders the complete site and commits only on success.
13. Send the submitter the deployed project URL and submission ID.

## Failure and archive

- On validation failure, store `needs_correction` and email the failed checks.
- An archive request changes the public status and keeps only the content
  explicitly intended to remain visible.
- A hide request removes the listing and public images immediately after
  identity/record matching.

## Required connections

- Microsoft Forms
- SharePoint or OneDrive for Business
- Microsoft 365 email
- GitHub connection or a narrowly scoped GitHub App/token
