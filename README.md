# remmap-cli

Open-source, zero-dependency thin clients for [RemMap Check](https://check.remmap.com): audit, fix and verify how ready a project is for AI agents, across websites, APIs/OpenAPI, MCP servers, A2A agent cards, and code repos/CLIs.

All scores, grades and fix files come from the RemMap Check service. The clients contain no scoring logic.

| Package | Folder | Install |
|---|---|---|
| Python `remmap-check` (CLI + SDK) | [`python/`](python/) | `pip install remmap-check` or `uvx remmap-check` |
| Node `@remmap/check` (CLI + ESM SDK) | [`npm/`](npm/) | `npx @remmap/check` |
| GitHub Action `remmap-check-action` | [`action.yml`](action.yml) | `uses: remmapai/remmap-cli@v0` |

## Commands (identical in Python and Node)

```bash
remmap-check audit <target> [--json] [--min-score N] [--endpoint URL]
remmap-check fix [target] [--surface auto|website|api|mcp|a2a|repo] [--write DIR] [--dry-run] [--no-overwrite] [--json]
remmap-check init [--surface repo|api|mcp|a2a|auto] [--name NAME] [--description DESC] [--write DIR] [--dry-run] [--json]
```

Exit codes: `0` success / score meets `--min-score`, `1` score below `--min-score`, `2` input, network or service error.

The Check -> Fix -> Verify loop: run `audit`, run `fix --write .` to write the returned files, deploy, then `audit` again.

Writes are confined to the `--write` directory: absolute paths, `..` segments, `.git` paths and symlink escapes are refused before anything is written.

## GitHub Action

```yaml
- uses: remmapai/remmap-cli@v0
  with:
    target: example.com
    min-score: "80"
    fail-on-below: "true"
```

Inputs: `target`, `surface`, `min-score`, `fail-on-below`, `command` (`audit` or `fix`), `endpoint`. Outputs: `score`, `grade`, `passed`.

## Development

```bash
python3 -m unittest discover -s tests/python -p 'test_*.py'   # Python client tests (offline)
node --test tests/node/                                          # Node client tests (offline)
python3 tests/action_smoke.py                                    # GitHub Action smoke test (offline)
(cd npm && npm pack --dry-run)                                   # npm package contents
```

See also [remmap-readiness-action](https://github.com/remmapai/remmap-readiness-action), the GitHub Action built on the same clients with an optional AI & MCP threat-feed gate.

## Links

- RemMap: https://remmap.com
- Source: https://github.com/remmapai/remmap-cli
- X: [@remmapai](https://x.com/remmapai)
- Contact: contact@remmap.com

## License

MIT. See [LICENSE](LICENSE).

## Baseline Security Check

Run RemMap's one-call baseline security check against any public URL/domain or local MCP/A2A/prompt file (calls https://remmap.com/api/baseline-check):

    remmap-check baseline https://example.com
    remmap-check baseline ./mcp-tools.json --json

Exit codes: 0 for pass or warn, 1 for fail, 2 for input/network error.
