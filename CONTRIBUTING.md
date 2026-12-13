# Contributing

All fayers-ai repos use the [MIT licence](https://opensource.org/license/mit). By contributing, you agree to license your work under it.

## Setup

Clone the repo and read its `README.md` and `AGENTS.md`. Python repos use `uv` and `just`:

```bash
uv sync
just    # lint, type-check, test
```

## Pull requests

- Open a PR against `main`.
- Keep it to one self-contained change, with its tests.
- Make sure the repo's checks pass before you ask for review.
- Follow the commit and PR rules in the repo's `AGENTS.md`.

A repo can add its own `CONTRIBUTING.md` for repo-specific steps. It must link back to this guide.

## Conduct and security

Follow the [code of conduct](https://github.com/fayers-ai/.github/blob/main/CODE_OF_CONDUCT.md). Report vulnerabilities as described in [SECURITY.md](https://github.com/fayers-ai/.github/blob/main/SECURITY.md).
