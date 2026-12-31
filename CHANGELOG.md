# Changelog

All notable changes to this project are documented here. Headings use `## [X.Y.Z] - YYYY-MM-DD`; the release workflow takes the notes from them.

## [Unreleased]

## [1.0.6] - 2026-12-31

### Changed

- Bump the test libraries `github.com/onsi/ginkgo/v2` to v2.40.0 and `github.com/onsi/gomega` to v1.47.2, with their indirect dependencies.
- CI now uses `golangci/golangci-lint-action` v10.0.0.

## [1.0.5] - 2026-12-12

### Changed

- Bump the test libraries `github.com/onsi/ginkgo/v2` to v2.36.0 and `github.com/onsi/gomega` to v1.45.0, with their indirect dependencies.

## [1.0.4] - 2026-12-12

### Fixed

- CI and release workflows now install the latest Go 1.27 patch (`check-latest`) instead of the runner's cached Go. v1.0.3 was never published: its release tests ran on Go 1.27.4 and govulncheck stopped it.
- This release includes the v1.0.3 changes (Go 1.27.5 rebuild, `golang.org/x/net` v0.64.0), since v1.0.3 was not published.

## [1.0.3] - 2026-12-11

### Changed

- Rebuilt with Go 1.27.5 to fix stdlib CVEs in `net/http`, `encoding/json`, `mime/multipart` and IDNA processing (CVE-2026-97044, -97048, -97049, -97050, -97053).
- Bump `golang.org/x/net` to v0.64.0 (CVE-2026-97044, CVE-2026-97047).

## [1.0.2] - 2026-11-30

### Changed

- Dropped the `github.com/jellydator/ttlcache` dependency. The whois cache is now a small built-in map with a one-hour TTL; behaviour is unchanged.

## [1.0.1] - 2026-11-16

### Changed

- Rebuilt with Go 1.27.4 to fix CVE-2026-97054 (net/http, `MaxBytesReader` on HTTP/1).
- Bump `github.com/onsi/ginkgo/v2` (test dependency).

## [1.0.0] - 2026-11-06

### Added

- Helm chart `charts/whatsmyip` with values for `config.include`, `config.exclude`, `config.whoisBaseURL` and `ingress.*`. Hardened security context and read-only root filesystem.
- CI workflow: gofmt, vet, tests with `-race`, golangci-lint, Trivy file system and image scans, Helm lint and template.
- Release workflow on `v*` tags: tests, Trivy-gated multi-arch image push (semver tags and `latest`), Helm chart push to `oci://ghcr.io/mnorrsken/charts`, GitHub release with notes from this file.
- Daily Trivy scan of `ghcr.io/mnorrsken/whatsmyip:latest` with SARIF upload to code scanning. Fails on fixable vulnerabilities.
- Dependabot for Go modules, GitHub Actions and Docker (weekly, grouped).
- Makefile targets: `build`, `run`, `test`, `race`, `vet`, `fmt`, `lint`, `helm-lint`, `docker-build`, `scan`, `clean`, `help`.
- Dark mode.

### Changed

- Image is built with `golang:1.27-alpine` and runs on `gcr.io/distroless/static-debian13:nonroot` as a non-root user. Templates are in `/app/templates`.
- Go dependencies updated; `go` directive is now 1.27.
- The copy button for the IP address is now a real `<button>`.
- The image is no longer pushed on every push to `main`. It is published only by the release workflow.

### Removed

- Tailwind CDN script. The page uses a small inline stylesheet and has no external requests for styling.
- Raw Kubernetes manifests in `deploy/`. Use the Helm chart.
- Workflow `docker-image.yml`.

### Security

- A forged `X-Forwarded-For` no longer shows whois info and headers to a public client. The header is used only when the direct peer is a private address, and is read right to left, so the client is the first address that is not a private proxy.
- Container runs as non-root with a read-only root filesystem and all capabilities dropped (Helm chart).
- Images and dependencies are scanned with Trivy in CI, before release, and daily.
- `golang.org/x/net` updated to v0.62.0, which fixes CVE-2026-78661 and CVE-2026-97045.
