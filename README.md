# bob-responses

## Response proposals

When someone submits a response proposal issue, GitHub Actions checks it and
opens a pull request. Review and merge the pull request to approve it; the
workflow never merges proposals automatically.

Before proposals can be processed, enable **Allow GitHub Actions to create and
approve pull requests** under [Settings > Actions > General > Workflow
permissions](https://github.com/nibl/bob-responses/settings/actions). The
workflow uses this repository's short-lived `GITHUB_TOKEN`; no personal token
is needed.
