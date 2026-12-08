# MCP setup guidance

Show the user only the section(s) for the missing server(s). Point them to the project's own install instructions for Claude Code. hachi-qa gives no install commands; those change over time and belong to each project's README. Do state the configuration hachi-qa needs.

MCP servers added mid-session load only after Claude Code restarts, so tell the user: install, restart Claude Code, then run `/hachi-qa` again.

## Playwright MCP — drives the browser

- Install guide: https://github.com/microsoft/playwright-mcp (Claude Code section)
- Recommended config: isolated mode (`--isolated`), so each QA run starts logged out and clean and avoids the browser-profile lock. Headless is optional; leave it headed to watch the run.

## Chrome DevTools MCP — inspects console, network, performance

- Install guide: https://github.com/ChromeDevTools/chrome-devtools-mcp (see its Claude Code client configuration doc; it is also installable as a Claude Code plugin)
- Recommended config: isolated mode (`--isolated`), a temporary profile cleared when the browser closes.

## Kubernetes MCP — pod health and logs, read-only

- Install guide: https://github.com/containers/kubernetes-mcp-server (its Claude Code getting-started doc)
- Required config: **read-only mode**. It is set in the server's TOML config file with `read_only = true` (the older `--read-only` CLI flag is no longer accepted). hachi-qa will use this server only if it runs read-only.
- Recommended: point it at a kubeconfig whose identity has a view-only RBAC role. `read_only` is a best-effort guardrail; RBAC is the real boundary.

The server has no port-forward tool. hachi-qa opens port-forwards with `kubectl port-forward` through Bash, the one exception to read-only.

**Declining the install:** hachi-qa falls back to read-only `kubectl` (`get`, `describe`, `logs`) through Bash and records the fallback in the report.
