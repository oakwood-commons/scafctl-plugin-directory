# AGENTS.md

Agent guide for `oakwood-commons/scafctl-plugin-directory`, a scafctl provider plugin exposing the `directory` provider for listing, creating, removing, copying, and moving directories.

## Commands

Repository tasks live in root `actions.yaml`. Run them with `scafctl run action <name>`:

~~~bash
scafctl run action build         # Build dist/scafctl-plugin-directory(.exe on Windows) (CGO_ENABLED=0)
scafctl run action test          # Run unit tests with -race and -shuffle=on
scafctl run action test-cover    # Run tests with atomic coverage into cover/cover.out
scafctl run action format-check  # Fail if any Go file needs gofmt -s
scafctl run action lint          # Run golangci-lint run ./...
scafctl run action lint-fix      # Run golangci-lint run --fix ./...
scafctl run action bench         # Run benchmarks with memory allocation stats
scafctl run action clean         # Remove dist/, cover/, coverage.out
scafctl run action ci            # Full local gate: format-check, lint, test, build
~~~

Validate solution definitions after editing `actions.yaml` or `examples/solution.yaml`:

~~~bash
scafctl validate -f actions.yaml
scafctl validate -f examples/solution.yaml
~~~

To test `examples/solution.yaml` against a locally built binary before publishing:

~~~bash
scafctl run action build
scafctl build plugin --force --name directory --kind provider --version 99.0.0 --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-directory$(go env GOEXE)"
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml
~~~

## Package Layout

- `cmd/scafctl-plugin-directory/main.go`: Plugin entrypoint calling `sdkplugin.Serve(&directory.Plugin{})`.
- `internal/directory/provider.go`: `directory.Plugin` implementation of the scafctl `ProviderPlugin` interface (`list`, `mkdir`, `rmdir`, `copy`, and `move` operations).
- `internal/directory/provider_test.go`: Unit tests for `directory.Plugin`.
- `internal/directory/provider_benchmark_test.go`: Benchmarks for `directory.Plugin`.
- `actions.yaml`: Root scafctl Solution defining local and CI tasks.
- `examples/solution.yaml`: Minimal runnable example solution exercising the `directory` provider.
- `.github/workflows/ci.yaml`: Calls `oakwood-commons/.github/.github/workflows/go-ci.yml@v1` (`CI / DCO`, `CI / Lint`, `CI / Test`, `CI / Validate`).
- `.github/workflows/release.yaml`: Calls `oakwood-commons/.github/.github/workflows/plugin-release.yml@v1` using built-in `GITHUB_TOKEN`.

## Key Invariants

- **Provider contract coherence**: `GetProviders`, `GetProviderDescriptor`, `ExecuteProvider`, `DescribeWhatIf`, `ConfigureProvider`, `ExecuteProviderStream`, `ExtractDependencies`, and `StopProvider` must agree on `ProviderName` (`"directory"`), operations (`list`, `mkdir`, `rmdir`, `copy`, `move`), and capabilities (`CapabilityFrom`, `CapabilityAction`). Every declared capability in `Descriptor.Capabilities` MUST have a matching entry in `Descriptor.OutputSchemas`.
- **Path containment and symlink safety**: Preserve output-directory containment checks (`validatePathContainment`) when an output directory is configured in action mode, skip symlinks during directory traversal and recursive copy, and preserve `copyFile` TOCTOU `Lstat`/`SameFile` verification.
- **Dry-run and WhatIf safety**: Dry-run mode must never create, remove, copy, or move directories on disk; `DescribeWhatIf` must remain side-effect-free.
- **Formatting, lint, and vulnerability hygiene**: Keep all Go code `gofmt -s` clean and pass `golangci-lint` (`.golangci.yml`), `go mod tidy` with zero diff, and `govulncheck ./...` with zero reachable vulnerabilities.
- **Testing**: Write table-driven tests using `testify`, keep tests `-race`-clean, and maintain 70%+ coverage on new or changed code.

## Commits and PRs

- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Every commit must include both DCO sign-off (`-s`) and a cryptographic signature (`-S`): `git commit -s -S`.
- Keep all code, comments, docs, and examples strictly public open-source content.
- Required pull request checks are `CI / DCO`, `CI / Lint`, `CI / Test`, and `CI / Validate`.
- Follow `REVIEW.md` for code review criteria.
