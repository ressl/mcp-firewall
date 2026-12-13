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
