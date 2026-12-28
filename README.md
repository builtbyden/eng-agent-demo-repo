# eng-agent-demo-repo

Synthetic Python sandbox target for [`builtbyden/engineering-agent`](https://github.com/builtbyden/engineering-agent).

This repository intentionally contains a single module (`src/api_client.py`) with six seeded engineering bugs (marked `BUG(n):` in source) and a passing starter test suite that does not cover them — allowing end-to-end testing of `eng-agent issue`, `eng-agent review`, and `eng-agent audit` without touching a production codebase.

## Live Agent Artifact

- **Input Issue:** [`#1 — Add bounded exponential retry behavior for 429 and 503 responses`](https://github.com/builtbyden/eng-agent-demo-repo/issues/1)
- **Generated Output:** **[Draft PR #3 (open, human-merge required)](https://github.com/builtbyden/eng-agent-demo-repo/pull/3)** — `+146 / -22`, regression tests added, 9/9 acceptance criteria verified against the actual diff.
- **Seeded Reference Findings:** [`expected-findings.md`](expected-findings.md)

## Run tests locally

```bash
python3 -m pytest tests
```

> Note: This is a synthetic sandbox only — `_send` is a seam designed to be mocked in tests and makes no network requests.
