<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Supscale/sculdoc-publish-action/main/.github/assets/banner-light.png">
	<img alt="Sculdoc publish action: PDF documents, exact at every render" src="https://raw.githubusercontent.com/Supscale/sculdoc-publish-action/main/.github/assets/banner-dark.png">
</picture>

# Sculdoc Publish Action

[![Release](https://img.shields.io/github/v/release/Supscale/sculdoc-publish-action)](https://github.com/Supscale/sculdoc-publish-action/releases)
[![License](https://img.shields.io/github/license/Supscale/sculdoc-publish-action)](https://github.com/Supscale/sculdoc-publish-action/blob/main/LICENSE)
[![Docs](https://img.shields.io/badge/docs-sculdoc.com-7c3aed)](https://sculdoc.com/en/docs/integration)

Templates as code for [Sculdoc](https://sculdoc.com): publish the templates kept in a repository from its CI, or
check them on a pull request without publishing anything. A JavaScript action (Node 24) that runs the `sculdoc` CLI
in process: nothing to install.

[Sculdoc](https://sculdoc.com) turns your data into PDF documents from versioned templates: the same template version
gives the same document, today and in ten years (PDF/A-2b, PDF/UA-1, Factur-X, electronic seal). Every publication
is an immutable version with its changelog and its data contract; this action keeps the templates of a repository and
their published versions in step.

## Usage

```yaml
name: Sculdoc templates
on:
    pull_request:
    push: { branches: [main] }
permissions:
    contents: read
    pull-requests: write # comment of the dry run
jobs:
    templates:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v4
            - uses: Supscale/sculdoc-publish-action@v1
              with:
                  api-url: ${{ vars.SCULDOC_URL }}
                  api-key: ${{ secrets.SCULDOC_PUBLISH_KEY }} # API key with `publish` access
                  dir: templates # one template directory, or a directory of template directories
```

On a **pull request**, every template is checked exactly as a publication would be and diffed against its latest
version; the report (changes of the data contract, ⚠️ breaking changes, changed nodes) is posted as a comment, updated
on each push. On **`main`**, every template whose content differs from its latest version is saved as a draft and
published.

## Inputs

| Input | Default | Description |
|---|---|---|
| `api-url` | — | Origin of the Sculdoc API, without `/v1` (e.g. `https://sculdoc.com`) |
| `api-key` | — | API key of the organization with `publish` access, from a secret; masked in the logs |
| `dir` | `.` | A template directory (with `sculdoc.json`), or a directory whose sub-directories are templates |
| `publish` | `true` | `false`: dry run only. **Never publishes on a `pull_request` event**, whatever this input says |
| `changelog` | `Published from commit <sha>` | Changelog of the publication |
| `against` | `latest` | Version the dry run compares with (a number or `latest`) |
| `comment` | `true` | Dry run on a pull request: post the report as a comment (one comment, updated) |
| `github-token` | `github.token` | Token used to comment (`pull-requests: write`) |

## Outputs

| Output | Description |
|---|---|
| `mode` | `publish` or `check` |
| `version` | One template: version published, or already current |
| `docs-url` | One template: URL of the generated documentation of that version (read with an API key) |
| `published` | One template: `true` when a new version was published |
| `versions`, `docs-urls` | JSON `{ "<slug>": … }` for every template |
| `valid` | Dry run: `true` when every template would be published |
| `breaking` | Dry run: `true` when a change breaks the data contract of the compared version |

## Behavior

- **Publication**: `sculdoc template sync --json` for each template: local validation, upload of the fonts and
  assets, draft, then publication when the content differs from the latest version.
- **Dry run**: `sculdoc template check --json` (`POST /v1/templates/{t}/check`): the checks of a publication and the
  diff, nothing stored; only assets, inert until a version references them, are uploaded, never fonts. The report is
  written to the job summary and, on pull requests, as a comment. The step fails when a template would be refused.
- A breaking change does not fail the step: it is reported, and callers that pin a version keep it.

The template directory layout and the CLI used outside GitHub are described in the
[integration guide](https://sculdoc.com/en/docs/integration).

## Versioning

Releases follow [Semantic Versioning](https://semver.org). The tag `v1` moves to the latest `1.x.y` release: pin
`@v1` to receive fixes and additions, or a full tag (`@v1.2.0`) or a commit SHA to change only when you choose. Each
release is described in [CHANGELOG.md](https://github.com/Supscale/sculdoc-publish-action/blob/main/CHANGELOG.md).

## Support

- [Integration guide](https://sculdoc.com/en/docs/integration) · [CLI](https://github.com/Supscale/sculdoc-cli)
  · [API reference](https://sculdoc.com/en/docs/api)
- Questions and bug reports: [issues of this repository](https://github.com/Supscale/sculdoc-publish-action/issues), or
  [contact@supscale.com](mailto:contact@supscale.com).

## Security

Please do not report a vulnerability in a public issue: follow [SECURITY.md](https://github.com/Supscale/sculdoc-publish-action/blob/main/SECURITY.md).

## License

See [LICENSE](https://github.com/Supscale/sculdoc-publish-action/blob/main/LICENSE). Copyright 2026 Supscale.
