# remmap-cli

[![PyPI](https://img.shields.io/pypi/v/remmap-check.svg)](https://pypi.org/project/remmap-check/)
[![npm](https://img.shields.io/npm/v/@remmap/check.svg)](https://www.npmjs.com/package/@remmap/check)
[![Publish to PyPI](https://github.com/remmapai/remmap-cli/actions/workflows/publish-pypi.yml/badge.svg)](https://github.com/remmapai/remmap-cli/actions/workflows/publish-pypi.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![RemMap](https://img.shields.io/badge/RemMap-remmap.com%2Ftools-0b7285.svg)](https://remmap.com/tools)

Open-source, zero-dependency thin clients for [RemMap Check](https://check.remmap.com): audit, fix and verify how ready a project is for AI agents, across websites, APIs/OpenAPI, MCP servers, A2A agent cards, and code repos/CLIs.

All scores, grades and fix files come from the RemMap Check service. The clients contain no scoring logic.

| Package | Folder | Install |
|---|---|---|
| Python `remmap-check` (CLI + SDK) | [`python/`](python/) | `pip install remmap-check` or `uvx remmap-check` |
| Node `@remmap/check` (CLI + ESM SDK) | [`npm/`](npm/) | `npx @remmap/check` |
| GitHub Action `remmap-check-action` | [`action.yml`](action.yml) | `uses: remmapai/remmap-cli@v0.3.0` |

**More from RemMap:** [Tools](https://remmap.com/tools) · [Threat feed](https://remmap.com/threats) · [Crosswalk drift report](https://remmap.com/reports/crosswalk-drift) · [remmap.com](https://remmap.com)

## 30-second quickstart

~~~bash
# Python
pip install remmap-check
remmap-check audit example.com
remmap-check baseline example.com
remmap-check lint .

# Node.js
npx @remmap/check audit example.com
~~~

On macOS/Linux you can also install with Homebrew, and on Windows with Scoop:

~~~bash
brew install remmapai/tap/remmap-check
~~~

~~~powershell
scoop bucket add remmap https://github.com/remmapai/scoop-bucket
scoop install remmap/remmap-check
~~~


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
- uses: remmapai/remmap-cli@v0.3.0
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
- Tools: https://remmap.com/tools
- Threat feed: https://remmap.com/threats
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


## Offline lint (v0.3.0)

remmap-check lint scans a local repository for risky A2A Agent Cards, MCP server configurations and agent instruction files. It reads local files only and never uses the network.

```bash
remmap-check lint .                                   # text report, exits 1 on high or critical findings
remmap-check lint . --fail-on medium                  # stricter gate
remmap-check lint . --format sarif --output remmap.sarif
remmap-check lint --list-rules                        # rule IDs, severities and guidance
```

Files scanned: Agent Cards (agent-card.json, .well-known/agent.json, .well-known/agent-card.json), MCP configs (mcp.json, .mcp.json, claude_desktop_config.json, cursor_config.json, mcp_config.json and similar), and instruction files (SKILL.md, AGENTS.md, CLAUDE.md, .cursor/rules/*.mdc). Dependency and build folders (.git, node_modules, .venv, dist, build) and symlinks are skipped.

| Rule | Severity | What it flags |
|---|---|---|
| RMM-A2A-001 | high | Agent Card declares no authentication |
| RMM-A2A-002 | medium / low | No OAuth 2.x or OpenID Connect scheme, or no Protected Resource Metadata hint |
| RMM-A2A-003 | high | Plain http:// URL in an Agent Card |
| RMM-A2A-004 | high | Agent Card URL targets a loopback, private, link-local, Tailscale or .local host |
| RMM-A2A-005 | medium | Wildcard or overly broad capabilities, scopes or skill access |
| RMM-A2A-006 | high | Override, concealment or exfiltration directives in skill descriptions |
| RMM-A2A-007 | high | Hidden or bidirectional Unicode characters in an Agent Card |
| RMM-A2A-008 | low | Agent Card is not valid JSON |
| RMM-MCP-001 | critical | Hardcoded token, key or password in MCP env, headers or args |
| RMM-MCP-002 | high | Remote MCP server URL targets 0.0.0.0, loopback, private, Tailscale or .local hosts |
| RMM-MCP-003 | medium | Unpinned package run through npx, uvx, bunx or pipx |
| RMM-MCP-004 | high | MCP server launched through a shell or with shell metacharacters |
| RMM-MCP-005 | high | Tool-poisoning or prompt-injection directive in MCP configuration |
| RMM-MCP-006 | medium | Remote MCP server URL uses plain http:// |
| RMM-MCP-007 | high | Hidden or bidirectional Unicode characters in MCP configuration |
| RMM-MCP-008 | low | MCP configuration is not valid JSON |
| RMM-SKILL-001 | high | Hidden or bidirectional Unicode characters in instruction files |
| RMM-SKILL-002 | high | Override or concealment directives (prompt injection) |
| RMM-SKILL-003 | critical | Credential access or exfiltration instructions |
| RMM-SKILL-004 | high | Download-and-execute instructions (curl piped to sh, base64 piped to bash) |

Findings report the rule, file and line, and never repeat secret values. Exit codes for lint: 0 no finding at or above --fail-on, 1 at least one finding at or above --fail-on, 2 input error. --fail-on accepts critical, high, medium, low or none (default high).

## SARIF output for GitHub code scanning

lint, baseline, audit and check (an alias of audit) accept --format sarif and --output PATH. The output is SARIF v2.1.0 and can be uploaded with github/codeql-action/upload-sarif so findings appear in the repository's Security, Code scanning tab and as inline pull request annotations.

```yaml
name: RemMap lint
on: [push, pull_request]

permissions:
  contents: read
  security-events: write

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install remmap-check
      - run: remmap-check lint . --format sarif --output remmap.sarif
      - uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: remmap.sarif
```

## pre-commit

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/remmapai/remmap-cli
    rev: v0.3.0
    hooks:
      - id: remmap-lint
```

The hook runs remmap-check lint on the repository before each commit. Pass args such as [--fail-on, medium] in your config to change the gate.
