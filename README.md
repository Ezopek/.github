# .github

Default community health files for the `Ezopek` account. GitHub applies them to every repository of the account that has no file of its own of the same kind, whatever the repository's visibility.

- Issue forms and `config.yml` in `.github/ISSUE_TEMPLATE`: bug, feature, task and discussion, with blank issues disabled. A repository that has its own `.github/ISSUE_TEMPLATE` uses none of these.
- `.github/pull_request_template.md`: the default pull request description.
- `SECURITY.md`: how to report a vulnerability privately.

The forms set the labels `bug`, `enhancement`, `task`, `discussion` and `needs-triage`. GitHub applies a label only if it exists, so create these labels in each repository where the forms are used.

Changes here take effect on the default branch only.
