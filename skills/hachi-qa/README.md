# hachi-qa

**Version:** 1.0.0-beta.3

**Prove it works.** `/hachi-qa` acts as a QA engineer: it reads the spec for your change, then tests the running application from the outside — clicking through the web UI, calling the API, running the CLI — and reports what passed, what failed, and what was not covered.

It tests **blind**: test cases come from the spec, never from the code. So it checks what was asked for, not what was built.

## Install

Claude Code picks up skills from a `skills/` folder. Copy (or symlink) this `hachi-qa` folder into one of them:

| Scope | Location | Command |
|---|---|---|
| All your projects | `~/.claude/skills/hachi-qa/` | `cp -R skills/hachi-qa ~/.claude/skills/` |
| One project, shared with the team via git | `<project>/.claude/skills/hachi-qa/` | `cp -R skills/hachi-qa <project>/.claude/skills/` |

To pick up updates automatically, symlink instead of copying:

```sh
ln -s "$(pwd)/skills/hachi-qa" ~/.claude/skills/hachi-qa
```

Restart Claude Code, then type `/hachi-qa` — it should appear in the slash-command list.

## Usage

Run it from the project root once the implementation is done. Only you can start it — Claude never runs it on its own.

```
/hachi-qa
```

Works best with an [OpenSpec](https://github.com/Fission-AI/OpenSpec) change in `openspec/changes/`. Without one, it looks for a spec or issue you point to, then the PR description, and finally asks you what to test.

### What it asks you

Before touching anything, it asks in one round:

| Question | Example answer |
|---|---|
| Which spec / OpenSpec change | `add-order-csv-export` |
| App type(s) affected | Web + API |
| Target instance | `localhost` or `https://shop.staging.example.com` |
| Frontend URL / API base URL | `http://localhost:3000` / `http://localhost:8080` |
| How to run or access it | `make dev` (it starts and stops it) or a URL (you run it) |
| CLI build command | `go build -o $OUT ./cmd/hachi` |
| *Remote only:* what it may do to app content | Read / Read+Write / Read+Write+Delete |
| *Kubernetes only:* is the current context right | `staging-eks` / `shop` → yes |
| Test credentials | `qa-admin` / password |

It may also ask which other repos or apps use a changed endpoint or package. If you don't know, it tests only the current implementation and lists the unchecked consumers as not covered.

### What you get

**In chat**, right after the run:

```
❌ FAIL — CSV export works, but an empty date range returns 500.

| ✅ Pass | ❌ Fail | ⛔ Blocked | ⏭️ Not run | ❔ Untestable | Total |
| 6       | 1       | 1          | 1          | 1             | 10    |

| Case | Requirement / Surface | Scenario                            | Status | Note                          |
| S1   | Export orders as CSV  | Export button visible to admins     | ✅     |                               |
| S4   | Export orders as CSV  | Empty range yields header-only file | ❌     | 500 instead of header-only CSV |
| R1   | GET /api/orders       | Regression smoke                    | ✅     |                               |
...

Report: qa-reports/2026-12-08-add-order-csv-export.md
```

**On disk**, `qa-reports/<YYYY-MM-DD>-<slug>.md` in the project root, plus an evidence folder of screenshots and command output beside it. The report has:

- **Verdict** — ✅ PROVEN (everything passed), ⚠️ INCOMPLETE (nothing failed but something wasn't tested), ❌ FAIL.
- **Environment** — target, commit, permissions, kube context, MCPs used.
- **Impact map** — every changed surface, every repo → feature it affects, and which case covered it.
- **Spec coverage** — every spec scenario with its status and evidence.
- **Failures** — expected vs observed, repro steps.
- **Regression smoke** — basic checks on affected features with no spec.
- **Not covered** — everything blocked, skipped, or untestable, and why.
- **Spec gaps** — scenarios too vague to test as written, and how they were read.
- **Leftover test data** — anything it created but wasn't allowed to delete.

Re-running on the same day writes `…-2.md`, `…-3.md`; nothing is overwritten. Whether to commit `qa-reports/` is up to you.

### Result statuses

| Status | Meaning |
|---|---|
| ✅ PASS | Behaviour matches the spec |
| ❌ FAIL | Behaviour differs — repro steps included |
| ⛔ BLOCKED | Couldn't get there (env down, 2FA, missing MCP). You're asked once to unblock, then it retries |
| ⏭️ NOT RUN | Deliberately skipped (needs a permission you didn't grant, out of scope) |
| ❔ UNTESTABLE | Can't be observed from outside |

## Prerequisites

Only what your change needs — it checks after looking at what changed:

| Change touches | Needs |
|---|---|
| Web UI, or an endpoint a UI uses | Playwright MCP and/or Chrome DevTools MCP |
| HTTP API | `curl` |
| CLI | the project's toolchain to build it |
| App hosted on Kubernetes | `kubectl` + Kubernetes MCP (read-only) |

Install the MCPs by following each project's own Claude Code instructions. If one is missing when you run `/hachi-qa`, it links you to that guide, tells you the configuration it needs (e.g. Kubernetes MCP must run read-only), and asks whether to stop or carry on with those cases blocked. Details: [references/mcp-setup.md](references/mcp-setup.md).

## Safety

- **Never changes your code**, tests, or specs. Failures become findings, not fixes.
- **Kubernetes is read-only**: get, describe, logs. The one exception is `kubectl port-forward`, announced up front and closed at the end.
- **Remote instances**: it only reads, writes, or deletes app content as far as you allow, and warns separately on anything that looks like production.
- **CLI runs are sandboxed**: built into a temp dir, run with a temporary `HOME`, never installed globally.
- Anything it creates is tagged `hachi-qa-<timestamp>` so you can find it.
- Credentials never appear in the report or evidence.
- Your project's own automated test suites are not run — the report says so.

## How it works

Three roles keep the testing blind:

1. **Orchestrator** (main session) — reads only specs and build files, asks you the setup questions, writes the report.
2. **Scout** (read-only subagent) — reads the diff and returns only the *surfaces* that changed (endpoints, pages, commands) and who uses them. No code leaves the scout.
3. **Tester** (fresh subagent) — gets the spec, the surfaces, and access details, then tests. It never sees the implementation, even if the same session wrote it.

| File | Purpose |
|---|---|
| [SKILL.md](SKILL.md) | The workflow Claude follows |
| [references/scout-prompt.md](references/scout-prompt.md) | Scout brief and output format |
| [references/tester-prompt.md](references/tester-prompt.md) | Tester brief, statuses, evidence rules |
| [references/report-template.md](references/report-template.md) | Report structure |
| [references/mcp-setup.md](references/mcp-setup.md) | MCP install and config |
