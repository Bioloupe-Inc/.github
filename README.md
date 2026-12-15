# .github

Settings shared by every Bioloupe-Inc repository.

| Path                                          | What it does                                                                                           |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `renovate-config.json`                        | The org's Renovate preset. Every repository on Renovate extends it.                                    |
| `renovate.json`                               | Renovate for this repository (keeps the validate workflow's pins current).                             |
| `ISSUE_TEMPLATE/`, `pull_request_template.md` | Default issue forms (Bug, Feature, Task) and PR template for repositories that have none of their own. |
| `.github/workflows/validate.yml`              | Validates the preset on every PR, because a broken preset stops Renovate everywhere.                   |

GitHub applies the default issue forms and PR template only while this
repository is **public**. A repository with its own `.github/ISSUE_TEMPLATE/`
folder uses only its own forms. The Renovate preset works either way.

## Using the Renovate preset

A repository's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>Bioloupe-Inc/.github:renovate-config"]
}
```

The Renovate GitHub App needs access to this repository and to the one using
it (organization Settings → GitHub Apps → Renovate → Repository access).

What the preset does:

- Runs on the 1st of each month, Europe/Tirane time.
- Waits 7 days after a release before proposing it.
- Puts every minor, patch and digest update in one "Monthly dependency updates"
  PR that merges itself once the repository's PR checks pass. A repository with
  no PR checks never automerges.
- Gives each major its own PR, which waits for a person.
- Opens security fixes at any time, grouped as "Security updates" and labelled
  `security`. This reads the repository's Dependabot alerts, so keep alerts on.
- Refreshes lock files monthly.

A repository adds only the rules that are its own. Its `packageRules` run after
the preset's, so a repository rule wins: the monorepo keeps one PR per update,
and infra never automerges.

## Changing the preset

A change reaches every repository on Renovate's next run. Open a PR, let
`validate` pass, and keep rules that only one repository needs in that
repository's own `renovate.json`.
