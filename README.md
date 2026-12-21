# hook-jira

[![Latest Release](https://img.shields.io/github/v/release/SemRels/hook-jira?label=version&color=blue)](https://github.com/SemRels/hook-jira/releases/latest)
[![CI](https://github.com/SemRels/hook-jira/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/hook-jira/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/hook-jira)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/hook-jira/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/hook-jira)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/hook-jira)](https://api.reuse.software/info/github.com/SemRels/hook-jira)

Creates or updates Jira release metadata for the semrel version being published.

This plugin is distributed as the standalone Go binary
`semrel-plugin-hook-jira`. Semrel executes the binary as a subprocess, provides
plugin configuration through `SEMREL_PLUGIN_*` environment variables, provides
release context through `SEMREL_*` environment variables, reads standard output,
and treats exit code `0` as success and any non-zero exit code as failure.
Install the binary in `~/.semrel/plugins/` or anywhere on your `$PATH`.

## Installation

```sh
semrel plugin install @semrel/hook-jira
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/hook-jira/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/hook-jira:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/hook-jira:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/hook-jira/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```


## Configuration

```yaml
plugins:
  - uses: "@semrel/hook-jira"
    phase: release
    args:
      base_url: "https://jira.example.com"
      token: "${JIRA_TOKEN}"
      project: "REL"
      fix_version_template: "{{ .Version }}"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `base_url` | `SEMREL_PLUGIN_BASE_URL` | Required | Base URL of the Jira instance. | None |
| `token` | `SEMREL_PLUGIN_TOKEN` | Required | Jira API token. | None |
| `project` | `SEMREL_PLUGIN_PROJECT` | Required | Jira project key. | None |
| `fix_version_template` | `SEMREL_PLUGIN_FIX_VERSION_TEMPLATE` | Optional | Template used to generate the Jira fix version name. | Built-in template |

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Resolved release version for the current run. |
| `SEMREL_TAG_NAME` | Git tag name semrel will create or publish. |
| `SEMREL_NEXT_VERSION` | Next version computed by semrel for the release. |
| `SEMREL_CHANGELOG` | Generated changelog text for the release. |
| `SEMREL_DRY_RUN` | Whether semrel is running in dry-run mode. |

## Example behavior

The plugin creates or updates the Jira fix version for the release and can
attach changelog details so the project release view stays in sync with semrel.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/hooks/hook-jira/
