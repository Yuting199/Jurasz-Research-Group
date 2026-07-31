# Content intake

This directory specifies the future Microsoft Forms → Power Automate → GitHub
workflow for member profiles and projects.

## Publishing model

- The default mode is **automatic**.
- A submission is a request to publish, not a preview.
- There is no PI or administrator approval queue.
- A submission is published only after deterministic validation succeeds.
- Validation failures are returned to the submitter for correction.
- Removal requests bypass normal publication validation and hide the affected
  content as soon as its identity can be verified.
- Every published change remains reversible through Git history.

The public website stays fully static. Microsoft Forms and SharePoint/OneDrive
handle intake and private file storage; Power Automate normalizes submissions;
GitHub Actions validates, commits and deploys public content.

## Files

- `automatic-publication.md`: lifecycle, validation and privacy rules.
- `microsoft-forms/member-profile-form.md`: exact member form specification.
- `microsoft-forms/project-information-form.md`: exact project form specification.
- `power-automate/member-flow.md`: member flow implementation outline.
- `power-automate/project-flow.md`: project flow implementation outline.
- `schemas/person-submission.example.yml`: normalized member payload.
- `schemas/project-submission.example.yml`: normalized project payload.

## Not yet connected

The Microsoft Forms, storage folders, Power Automate flows and GitHub credentials
must be created inside the group's Microsoft 365 and GitHub accounts. Do not add
a public “Update your profile/project” link until the real forms exist and have
been tested end to end.
