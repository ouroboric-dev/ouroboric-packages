# AGENTS.md

This repo holds a minimal package that identifies the Ouroboric project on PyPI.

- `python/`: the PyPI package (`pyproject.toml`, `src/ouroboric/`). Test with `uv run --project python pytest python/tests`.
- The command prints the name, a one-line description, the website and the source.
- Do not add dependencies. Do not add network access.
- Only a human publishes releases. Never handle registry tokens.
- Architecture: [docs/architecture.md](docs/architecture.md).

## Standards

This repo obeys these standards, merged from the top down. A lower one may add or tighten, never loosen.

1. [Ouroboric](https://github.com/ouroboric-dev/ouroboric/blob/main/standards/README.md)
