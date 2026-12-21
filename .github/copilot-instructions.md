# scafctl-plugin-directory - AI Agent Instructions

<!-- copilot-review:start -->
For pull request code review, follow the review contract in [`REVIEW.md`](../REVIEW.md) at the repo root. It is the single source of truth; do not duplicate it here.
<!-- copilot-review:end -->

## Overview

scafctl provider plugin implementing the **directory** provider. See [`AGENTS.md`](../AGENTS.md) for package layout and invariants.

## Key Patterns

- **Plugin SDK**: Uses `github.com/oakwood-commons/scafctl-plugin-sdk`
- **Entry point**: `cmd/scafctl-plugin-directory/main.go` calls `sdkplugin.Serve()`
- **Provider impl**: `internal/directory/provider.go` implements ProviderPlugin interface

## Conventions

- **Commits**: Use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)
- **Signing**: All commits must be GPG/SSH signed (`-S`) and include DCO sign-off (`-s`)
- **Errors**: Return errors with `fmt.Errorf("context: %w", err)`, don't panic

## Build & Test Commands

~~~bash
scafctl run action build         # Build the plugin binary
scafctl run action test          # Run tests with -race
scafctl run action format-check  # Verify gofmt -s formatting
scafctl run action lint          # Run linter
scafctl run action lint-fix      # Run linter with auto-fix
scafctl run action ci            # Full local CI pipeline
~~~

## Critical Rules

- **No hardcoded paths**: Use the SDK interfaces for all host interactions
- **Test coverage**: Every new file must have tests. Target 70%+ patch coverage
- **Git safety**: Never run git commit/push unless explicitly asked
