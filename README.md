# publisher-npm

[![Latest Release](https://img.shields.io/github/v/release/SemRels/publisher-npm?label=version&color=blue)](https://github.com/SemRels/publisher-npm/releases/latest)
[![CI](https://github.com/SemRels/publisher-npm/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/publisher-npm/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/publisher-npm)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/publisher-npm/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/publisher-npm)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/publisher-npm)](https://api.reuse.software/info/github.com/SemRels/publisher-npm)

`publisher-npm` is a semrel publisher plugin that runs `npm publish`,
`pnpm publish`, `yarn npm publish`, or `yarn publish` after semrel has selected
and written the release version.

This plugin is distributed as the standalone Go binary
`semrel-plugin-publisher-npm`. semrel starts the binary and talks to it over
the semrel gRPC plugin protocol (see [Protocol](#protocol)). Install the binary
in `~/.semrel/plugins/` or anywhere on your `$PATH`.

## Protocol

The plugin speaks only the semrel gRPC plugin protocol (ADR-001,
`PublisherPlugin.Publish`). It requires a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)). The legacy
env/stdout/exit-code protocol is no longer supported. Running the binary
directly prints a hint and exits with code 2. `--version` and `--info` print the
plugin version and its metadata.

The release context (version, dry-run, ...) comes only from semrel. Settings
come from `args:` and fall back to `SEMREL_PLUGIN_*` environment variables.
`NPM_TOKEN` and `ACTIONS_ID_TOKEN_REQUEST_URL` are read from the process
environment. The published package is reported as `name@version`.

## Features

- Autodetects `pnpm`, Yarn Berry, Yarn Classic, or `npm`
- Uses `NODE_AUTH_TOKEN` sourced from `SEMREL_PLUGIN_NPM_TOKEN`, or publishes
  tokenless via npm trusted publishing (OIDC)
- Supports dist-tags, npm provenance, and scoped package access flags
- Mirrors semrel dry-run mode without invoking the publish command

## Installation

```sh
semrel plugin install @semrel/publisher-npm
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/publisher-npm/cmd/plugin@latest
```

### Docker

```bash
docker pull ghcr.io/semrels/publisher-npm:latest
```

## Configuration

Each `args:` entry is a plugin setting. The equivalent environment variable is
`SEMREL_PLUGIN_<KEY>` (key uppercased, `-`/`.`/spaces replaced by `_`). A
setting in `args:` takes precedence. Plugin variables set in the process
environment, for example by a CI workflow, are used otherwise, and empty
`args:` values are ignored. Keep the token out of the config file: set
`SEMREL_PLUGIN_NPM_TOKEN` from a secret in your CI workflow (see [GitHub Actions
workflow](#github-actions-workflow)), or omit it and use OIDC.

```yaml
plugins:
  - uses: "@semrel/publisher-npm"
    phase: release
    args:
      npm_tag: latest             # SEMREL_PLUGIN_NPM_TAG
      npm_provenance: "true"      # SEMREL_PLUGIN_NPM_PROVENANCE
      npm_access: public          # SEMREL_PLUGIN_NPM_ACCESS
```

## `.semrel.yaml` example

```yaml
tagPrefix: "v"

plugins:
  - uses: "@semrel/condition-github-actions"
    phase: condition

  - uses: "@semrel/updater-npm"
    phase: pre-tag
    args:
      update_lockfile: "true"

  - uses: "@semrel/publisher-npm"
    phase: release
    args:
      npm_tag: latest
      npm_provenance: "true"
      npm_access: public
    # token: set SEMREL_PLUGIN_NPM_TOKEN in the workflow env, or use OIDC
```

## GitHub Actions workflow

Secrets belong in the workflow, not in `.semrel.yaml`. semrel passes its process
environment on to plugins, so set the token on the step that runs semrel:

```yaml
jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      id-token: write   # required for provenance and tokenless OIDC publishing
    steps:
      - uses: actions/checkout@v4
      - run: semrel release
        env:
          SEMREL_PLUGIN_NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

## Tokenless publishing with OIDC

On GitHub Actions with `permissions: id-token: write`, the plugin does not need
a token. When `ACTIONS_ID_TOKEN_REQUEST_URL` is set and
`SEMREL_PLUGIN_NPM_TOKEN` is empty, `NODE_AUTH_TOKEN` is left unset and npm
authenticates through [trusted
publishing](https://docs.npmjs.com/trusted-publishers).

Requirements:

- npm >= 11.5.1 on the runner.
- A trusted publisher (repository and workflow filename) configured for each
  package on npmjs.com.
- Remove `SEMREL_PLUGIN_NPM_TOKEN` from the workflow `env` (an empty value is
  ignored). If a token is set, it takes precedence.

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`, or as the
environment variable shown in the table (for example in your CI environment).

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `npm_token` | `SEMREL_PLUGIN_NPM_TOKEN` | Required unless dry-run or OIDC is available | npm auth token passed to the publish tool as `NODE_AUTH_TOKEN`. Omit it to publish with [npm trusted publishing](#tokenless-publishing-with-oidc). | _none_ |
| `npm_tag` | `SEMREL_PLUGIN_NPM_TAG` | Optional | Dist-tag passed as `--tag <value>`. | `latest` |
| `npm_provenance` | `SEMREL_PLUGIN_NPM_PROVENANCE` | Optional | When `true`, appends `--provenance` to the publish command. | `false` |
| `npm_access` | `SEMREL_PLUGIN_NPM_ACCESS` | Optional | When set to `public` or `restricted`, appends `--access <value>`. Useful for scoped packages. | _unset_ |

## Release context used

| Field | Description |
| --- | --- |
| `version` / `next_version` | Release version to publish (fallback when `package.json` has none). |
| `dry_run` | Whether semrel is running in dry-run mode. |

| Process environment variable | Description |
| --- | --- |
| `NPM_TOKEN` | Fallback for `SEMREL_PLUGIN_NPM_TOKEN`. |
| `ACTIONS_ID_TOKEN_REQUEST_URL` | Set by GitHub Actions when `permissions.id-token: write` is granted; enables tokenless publishing. |

## Package-manager detection

`publisher-npm` inspects the current working directory in this order:

1. `pnpm-lock.yaml` → `pnpm publish`
2. `yarn.lock` + `.yarnrc.yml` → Yarn Berry `yarn npm publish`
3. `yarn.lock` + `yarn --version >= 2` → Yarn Berry `yarn npm publish`
4. `yarn.lock` → Yarn Classic `yarn publish`
5. no matching lockfile → `npm publish`

## Dry-run behavior

In dry-run mode (`semrel release --dry-run`), the plugin reports the package
name, version, and publish command it would use, but it does not call `npm`,
`pnpm`, or `yarn`.

## Example output

```text
publisher-npm: [dry-run] would publish @semrels/demo@1.2.3 with npm publish --tag latest --provenance --access public
```

## Testing with semrel

Call the plugin through the semrel host instead of running the binary directly:

```bash
semrel plugin call ./bin/plugin --phase release --version 1.2.3 --dry-run \
  --arg npm_tag=next
```

## Development

```bash
go build ./...
go test ./...
go vet ./...
```

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-npm/
