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
      base_url: "https://example.atlassian.net"
      email: "release-bot@example.com"
      project_key: "REL"
      transition_name: "Done"          # optional
# Provide the API token as the CI secret SEMREL_PLUGIN_API_TOKEN.
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes the `args` to the plugin in the release context of the gRPC call.
Alternatively, set the environment variable shown in the table in the
environment semrel runs in (for example a CI secret). `args` take precedence
over the environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `base_url` | `SEMREL_PLUGIN_BASE_URL` | Required | Base URL of the Jira instance. Not required in dry-run. | None |
| `email` | `SEMREL_PLUGIN_EMAIL` | Required | Jira account email used for API authentication. Not required in dry-run. | None |
| `api_token` | `SEMREL_PLUGIN_API_TOKEN` | Required | Jira API token. Not required in dry-run. | None |
| `project_key` | `SEMREL_PLUGIN_PROJECT_KEY` | Required | Jira project key the version is created in. Not required in dry-run. | None |
| `transition_name` | `SEMREL_PLUGIN_TRANSITION_NAME` | Optional | Workflow transition applied to every issue key found in the changelog. | No transition |

## Release context used

The plugin reads these fields of the release context semrel sends with the
gRPC call. They are never read from the process environment.

| Field | Description |
| --- | --- |
| `version` | Resolved release version for the current run. |
| `tag_name` | Git tag name semrel creates; used when `version` is empty. |
| `next_version` | Next version computed by semrel; used as the last fallback. |
| `changelog` | Generated changelog text for the release. |
| `dry_run` | Whether semrel is running in dry-run mode. |

## Example behavior

The plugin creates a Jira version named after the release in the configured
project, using the changelog as its description, and marks it released. If
`transition_name` is set, every issue key found in the changelog (for example
`REL-123`) is moved through that transition. In dry-run mode it prints the
planned request (with the API token masked) instead of calling Jira.

## Protocol

hook-jira speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin). It requires a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)). It is a
`hooks` plugin: semrel calls `OnSuccess` after a successful release; `OnFail`
is a no-op.

The legacy protocol (release context in `SEMREL_*` environment variables,
output on stdout, result as exit code) is no longer supported. Running the
binary directly prints a hint and exits with code 2; `--version` and `--info`
still work.

## Try it locally

Use `semrel plugin call` to run the plugin like a release would, without
releasing anything:

```sh
semrel plugin call @semrel/hook-jira --phase release --version 1.2.3 --dry-run \
  --arg base_url=https://example.atlassian.net --arg email=bot@example.com --arg project_key=REL \
  --arg api_token="$JIRA_API_TOKEN"
```

`--dry-run` prints the payload that would create the Jira version (with the
token masked) without sending it. Add `--json` to print the full gRPC response,
including the dry-run summary.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/hooks/hook-jira/
