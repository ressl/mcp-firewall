# Working on MCP Firewall

Start with [the architecture](ARCHITECTURE.md) and [contribution guide](CONTRIBUTING.md).
The public prerelease and the current branch may differ. Use the [release guide](docs/releases.md) for distribution details.

## Navigate the repository

- `mcp_firewall/cli.py` defines the command-line interface. Examples should match the documented version.
- `mcp_firewall/config.py` and [the policy guide](docs/policies.md) describe configuration.
- Public SDK changes affect `mcp_firewall/sdk.py` and `docs/sdk-migration.md`. Dashboard changes belong with the [accessibility notes](ACCESSIBILITY.md).
- Use synthetic examples. Exclude private transcripts, customer policies and access details from test data and reports.

## Checks

In a clean, configured development environment, run `ruff check .`,
`ruff format --check .`, `mypy mcp_firewall` and `pytest -q`.
For documentation changes, check links and example option names. The CI workflow
also checks packaging and the macOS integration. State which environments were tested.

## Documentation and releases

Keep the example in [README.md](README.md) and the unreleased section in [CHANGELOG.md](CHANGELOG.md) current. Stage the changed guides, then follow the [index refresh instructions](https://github.com/ressl/.github/blob/9b3abcb83ca5d36ce42f20208f8bea1dc4857e49/project-checks/README.md) to update `llms.txt`. Preserve its curated introduction.

Use a [Semantic Versioning](https://semver.org/) tag such as `v1.2.3` or `v1.2.3-rc.1` for new releases. Attach any packaged files to the draft before publication. Publishing a release starts the source inventory and signed checksum workflow. Run **Release verification** manually to preview the inventory and checksums without publishing. Leave releases to the maintainer.
