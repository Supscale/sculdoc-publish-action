# @sculdoc/github-action

## 1.1.2

### Patch Changes

- Updated dependencies [793a116]
- Updated dependencies [9f07fb1]
  - @supscale/sculdoc-cli@0.3.2

## 1.1.1

### Patch Changes

- Updated dependencies [743d89d]
  - @supscale/sculdoc-cli@0.3.1

## 1.1.0

### Minor Changes

- 05f6947: **Open source under the Apache License 2.0.** The six official clients are now licensed under Apache-2.0 (formerly unlicensed): every package ships its `LICENSE` and `NOTICE` files, and declares the license in its metadata (`package.json`, `pyproject.toml`, `pom.xml`, `.csproj`, `composer.json`). The CLI and the GitHub action are free to use under their own license (`LICENSE` file), which allows using them, commercially included, but not modifying or reusing their code. The CLI (npm package and binaries) and the action now ship `THIRD_PARTY_NOTICES.md`, the licenses of the open source packages they bundle. Their metadata now links to their public repositories (`Supscale/sculdoc-node`, `sculdoc-python`, `sculdoc-java`, `sculdoc-dotnet`, `sculdoc-php`, `sculdoc-go`, `sculdoc-cli`) and shares one set of keywords.
  
  **Public registries.** The Python client is published on PyPI (`pip install sculdoc-client`), next to the TypeScript client and the CLI on npm. No change of behavior.

### Patch Changes

- 04fd0fe: Package pages in English. Every client has a complete README (installation, quick start, authentication, synchronous renders, jobs and batches, data contracts, typed errors with their codes, retries and idempotency, pagination, webhooks, method reference), complete package metadata (description, keywords, links to the integration guide and the API reference) and documented public API (JSDoc, docstrings, Javadoc, XML comments). The example of each client validates data, renders a pinned version, runs a batch and handles a typed error; it is run against a local API in CI. The TypeScript package also ships its examples and CHANGELOG, and its source maps embed their sources. The CLI help lists its environment variables and links the documentation. The Java package also ships a javadoc jar. No change of behavior, except the default changelog of `sculdoc template sync` and of the action, now `Published from commit <sha>`.
  
  Java client fixes: `validate(template, version, data)` sent the empty inline document `ir` that the generated model starts with, so the API checked an empty document instead of the data (`meta`, `masters`, `body`: invalid input) and the call could not succeed; `submitJob` and `runJob` sent an empty `items` list with a single-document job. Both empty defaults are now left out.
- Updated dependencies [93935b1]
- Updated dependencies [2d7309a]
- Updated dependencies [770686c]
- Updated dependencies [04fd0fe]
- Updated dependencies [74dc4f6]
- Updated dependencies [da0af04]
- Updated dependencies [05f6947]
- Updated dependencies [705c2fa]
  - @supscale/sculdoc-cli@0.3.0

## 1.0.1

### Patch Changes

- a834b0a: **Action up to date with M4 to M7**: it embeds CLI 0.2, whose document model follows its amendments of M4 to M7 (a template using them was refused locally by 1.0.0). Inputs and outputs unchanged. The publication refusals of M4 to M7 (constraints of the profiles, reserved root `page`, engine version, features of the plan) come from the API and affect every version of the action.
- Updated dependencies [a834b0a]
  - @sculdoc/cli@0.2.0
