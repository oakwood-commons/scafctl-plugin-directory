# scafctl-plugin-directory

Directory operations provider plugin for scafctl. Supports listing directory
contents with glob/regex filtering and optional checksums, as well as creating,
removing, copying, and moving directories.

## Installation

~~~bash
# Build from source using scafctl actions.yaml
scafctl run action build

# Or download from releases
gh release download --repo github.com/oakwood-commons/scafctl-plugin-directory
~~~

## Usage

Declare the `directory` plugin in `bundle.plugins` and reference the
**directory** provider in resolvers or workflow actions (see
[examples/solution.yaml](examples/solution.yaml) for a complete runnable
example):

~~~yaml
bundle:
  plugins:
    - name: directory
      kind: provider
      version: ">=0.2.1"

spec:
  resolvers:
    yamlFiles:
      resolve:
        with:
          - provider: directory
            inputs:
              operation: list
              path: "."
              relativeTo: solution
              filterGlob: "*.yaml"
              filesOnly: true
~~~

Validate and run the bundled example solution:

~~~bash
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml
~~~

## Development

Tasks are defined in [actions.yaml](actions.yaml) and executed with `scafctl`:

~~~bash
# Run tests
scafctl run action test

# Run tests with coverage
scafctl run action test-cover

# Check formatting (gofmt -s)
scafctl run action format-check

# Run linter
scafctl run action lint

# Build plugin binary
scafctl run action build

# Full local CI pipeline
scafctl run action ci
~~~

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

Apache-2.0 -- see [LICENSE](LICENSE) for details.
