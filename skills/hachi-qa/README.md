# hachi-qa

**Version:** 1.0.0-beta.5

**Prove it works.** `/hachi-qa` acts as a QA engineer: it reads the spec for your change, then tests the running application from the outside — clicking through the web UI, calling the API, running the CLI — and reports what passed, what failed, and what was not covered.

It tests **blind**: test cases come from the spec, never from the code. So it checks what was asked for, not what was built.

It tests **functionally**, like a non-developer: every verdict rests on what a user sees and does. Technical requirements (a Kafka event, a database row, a queue) are checked through their visible effect when there is one — "the new order appears on the dashboard" — and otherwise listed as not checked, for developers to cover with their own tests. Server logs, console errors, and failed requests are still collected and attached to failures; they never change a verdict.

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

Before touching anything, it runs one setup round. Choices come as clickable options; anything you type is asked in a numbered chat message, which you answer by number.

**Choices:**

| Question | Options |
|---|---|
| Scope | Full spec / Happy paths + regression smoke / Pick case IDs (with case counts) |
| Target | localhost / remote |
| *Remote only:* what it may do to app content | Read / Read+Write / Read+Write+Delete |
| *Kubernetes only:* is the current context right | `staging-eks` / `shop` → yes / no |
| *Time-bound cases:* run cases that need real time to pass | opt in / skip |
| *Many API/CLI cases:* run them in a parallel tester | yes (faster, more tokens) / no |

**Typed answers** (the message also lists every case with its ID):

| Question | Example answer |
|---|---|
| Case IDs (if you picked "Pick case IDs") | `S1, S3, S7, R1` |
| Which spec / OpenSpec change, app type(s) | `add-order-csv-export`, Web + API |
| Frontend URL / API base URL | `http://localhost:3000` / `http://localhost:8080` |
| How to run or access it | `make dev` (it starts and stops it) or a URL (you run it) |
| CLI build command | `go build -o $OUT ./cmd/hachi` |
| Test credentials | `qa-admin` / password |
| Cases with special needs | "S32, S37 need a second user" → `qa-viewer` / password, or "can't" |
| Longest wait for opted-in time-bound cases | `30 min` |

It may also ask which other repos or apps use a changed endpoint or package. If you don't know, it tests only the current implementation and lists the unchecked consumers as not covered.

### Scope, special needs, and time

- **Scope** — "Happy paths + regression smoke" runs one success scenario per requirement plus smoke checks on affected features: a quick sanity check rather than a full pass. The verdict covers only the scope you chose.
- **Special needs** — cases that need something you may not have (a second user, an admin action, a pod restart on a read-only cluster, Write/Delete permission) are listed up front. If you can't provide it, the case is marked ⛔ BLOCKED before testing and never attempted.
- **Time-bound cases** — cases that need real time to pass (an expiry, a TTL, a lifecycle rule) are skipped unless you opt in, and then run last, up to the wait you allow. Otherwise no single wait lasts more than 5 minutes.

### Watching progress

Each tester appends to `qa-reports/<date>-<slug>/progress.md` as it goes: a `▶ running` line when a case starts and a result line when it ends. Ask "is it stuck?" at any time — the case still marked running, and since when, is the answer. With a parallel API/CLI tester, there are two logs: `web/progress-web.md` and `api/progress-api.md`.

### What you get

**In chat**, right after the run:

```
❌ FAIL — scope: full spec (10 of 10 cases) — CSV export works, but exporting a date range with no orders shows "Something went wrong".

| ✅ Pass | ❌ Fail | ⛔ Blocked | ⏭️ Not run | ❔ Untestable | In scope |
| 6       | 1       | 1          | 1          | 1             | 10    |

| Case | Requirement / Surface | Scenario                            | Status | Note                                          |
| S1   | Export orders as CSV  | Export button visible to admins     | ✅     |                                               |
| S4   | Export orders as CSV  | Empty range yields header-only file | ❌     | Error message instead of an empty spreadsheet |
| R1   | GET /api/orders       | Regression smoke                    | ✅     |                               |
...

Report: qa-reports/2026-12-08-add-order-csv-export.md
```

**On disk**, `qa-reports/<YYYY-MM-DD>-<slug>.md` in the project root, plus an evidence folder of screenshots and command output beside it. The report has:

- **Verdict** — over the scope you chose: ✅ PROVEN (everything passed), ⚠️ INCOMPLETE (nothing failed but something wasn't tested), ❌ FAIL.
- **Environment** — scope, target, commit, permissions, kube context, MCPs used, testers and progress logs.
- **Impact map** — every changed surface, every repo → feature it affects, and which case covered it.
- **Spec coverage** — every spec scenario with its status and evidence.
- **Failures** — expected vs seen, repro steps, and a link to that case's logs.
- **Regression smoke** — basic checks on affected features with no spec.
- **Not covered** — everything blocked, skipped, or untestable, and why, including **technical requirements not checked**.
- **Spec gaps** — scenarios too vague to test as written, and how they were read.
- **Technical observations** — for developers: server logs, console errors, failed requests, pod health.
- **Leftover test data** — anything it created but wasn't allowed to delete.

Every section except Technical observations is written in plain language for non-developers. For each failed or blocked case, the evidence folder holds `<case>-logs.txt` with the server logs, console errors, and failed requests from that case's time window.

Re-running on the same day writes `…-2.md`, `…-3.md`; nothing is overwritten. Whether to commit `qa-reports/` is up to you.

### Result statuses

| Status | Meaning |
|---|---|
| ✅ PASS | What a user sees matches the spec |
| ❌ FAIL | What a user sees differs — repro steps and logs included |
| ⛔ BLOCKED | Couldn't get there (env down, 2FA, missing MCP, a 5-minute wait that never finished, a need you couldn't meet at setup). Blocked during testing → you're asked once to unblock, then it retries |
| ⏭️ NOT RUN | Deliberately skipped (outside the chosen scope, needs a permission you didn't grant, time-bound and not opted in, technical requirement with no visible effect) |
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
- **Kubernetes is read-only**: get, describe, logs — used only by the orchestrator for pod health and logs; testers have no cluster access. The one exception is `kubectl port-forward`, announced up front and closed at the end.
- **Remote instances**: it only reads, writes, or deletes app content as far as you allow, and warns separately on anything that looks like production.
- **CLI runs are sandboxed**: built into a temp dir, run with a temporary `HOME`, never installed globally.
- Anything it creates is tagged `hachi-qa-<timestamp>` (`hachi-qa-web-…` / `hachi-qa-api-…` with two testers) so you can find it.
- Credentials never appear in the report or evidence.
- Your project's own automated test suites are not run — the report says so.

## How it works

Three roles keep the testing blind:

1. **Orchestrator** (main session) — reads only specs and build files, turns each scenario into plain **Do / Expect** steps, asks you the setup questions, checks pod health, collects logs for failures, writes the report.
2. **Scout** (read-only subagent) — reads the diff and returns only the *surfaces* that changed (endpoints, pages, commands), who uses them, and what a user would notice change. No code leaves the scout.
3. **Tester** (fresh subagent, non-developer) — gets only the Do / Expect steps and access details, then tests. It never sees the implementation, even if the same session wrote it. If you opt in, a second tester takes the API/CLI cases in parallel, with its own evidence folder and test-data tag so the two never touch each other's work.

| File | Purpose |
|---|---|
| [SKILL.md](SKILL.md) | The workflow Claude follows |
| [references/scout-prompt.md](references/scout-prompt.md) | Scout brief and output format |
| [references/tester-prompt.md](references/tester-prompt.md) | Tester brief, statuses, evidence rules |
| [references/report-template.md](references/report-template.md) | Report structure |
| [references/mcp-setup.md](references/mcp-setup.md) | MCP install and config |
