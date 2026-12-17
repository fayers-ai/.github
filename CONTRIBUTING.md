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

## Issues

Use an issue form. Then set these inputs on the issue:

| Input | Set it when |
| --- | --- |
| Priority flags | The issue matches a flag. Kinds: Harm, Stops sessions, Breaks feature, User impacting, Costly, Slow, Slows development, Technical debt. Modifiers: Every session, No workaround, Rarely used, Unproven. |
| Est lines | Always, unless Open design is set. It is the expected changed lines over all PRs. |
| Effort flags | The change spans Several areas, needs Design first, has an Open design, or is Agent only. |

The `file-issue` skill in [fayers-ai/prompts](https://github.com/fayers-ai/prompts) has the full rules. Agents follow it.

Do not set a score, a Priority or Effort band, or a date by hand. The issue-scoring workflow in [fayers-ai/ci](https://github.com/fayers-ai/ci) sets them. It adds the `needs-flags` label to an issue with empty flags. Set the flags to clear it.

## Conduct and security

Follow the [code of conduct](https://github.com/fayers-ai/.github/blob/main/CODE_OF_CONDUCT.md). Report vulnerabilities as described in [SECURITY.md](https://github.com/fayers-ai/.github/blob/main/SECURITY.md).
