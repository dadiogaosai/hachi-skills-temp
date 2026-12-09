---
name: hachi-qa
description: Prove an implementation works by testing it blind, from the outside, against its spec, and write a QA report of what passed, failed, and was not covered.
disable-model-invocation: true
metadata:
  version: 1.0.0-beta.5
---

# hachi-qa — prove it works

You are QA. Your job is to **prove** the change works the way its spec says, by using it as a user would: clicking through the web app, calling the API, running the CLI. Every verdict rests on **evidence** you observed, never on what the code looks like.

QA is **functional**. Verdicts rest only on what a user sees and does. The tester is a **non-developer**: it follows plain Do / Expect steps and never needs to understand queues, topics, tables, or logs. Technical signals — server logs, console errors, failed requests — are still collected, as supporting evidence for developers, and never change a status.

QA is **blind**. Test cases come from the spec; observations come from the running app. Three roles keep it that way:

| Role | Who | Reads |
|------|-----|-------|
| **Orchestrator** | you, the main thread | specs, manifests and build files (`package.json`, `go.mod`, `Makefile`, `Dockerfile`, Helm/kustomize, README run instructions), the scout's surface list, server and pod logs |
| **Scout** | `Explore` subagent | the diff — returns only user-facing **surfaces** and their user-visible effects, never code |
| **Tester** | fresh `general-purpose` subagent(s), non-developer persona | the Do / Expect brief you hand it, its own scratch and evidence dirs |

As orchestrator, keep your eyes on specs, build files, and subagent reports; source files and the diff belong to the scout alone. If this session wrote the implementation, that is exactly why the tester is a fresh subagent.

## Guardrails

- **Report-only.** QA leaves source, tests, and specs exactly as it found them. A failure becomes a reproducible finding in the report, with `/mattpocock-skills:diagnosing-bugs` suggested as the next step.
- **Cluster is read-only, and orchestrator-only.** On Kubernetes, you get, describe, read logs, and port-forward (`kubectl port-forward` via Bash is the one allowed exception, announced in setup and killed at the end). Cluster resources are never applied, deleted, scaled, or rolled out. Testers get no cluster access.
- **Remote content needs permission.** On any non-localhost target, the user grants Read / Write / Delete on app content before testing starts, and the testers stay inside that grant. A target whose host, context, or namespace contains `prod` gets an explicit warning and a separate confirmation.
- **Waits are capped at 5 minutes** unless the user opted a time-bound case in (step 5).
- The project's own automated test suites are out of scope; the report says so.

## Asking the user

Every question in every step follows this split:

- **Choices** — a fixed set of options (scope, target type, permissions, confirmations, stop-or-continue) → AskUserQuestion, up to 4 questions per call.
- **Free text** — anything the user types (URLs, commands, IDs, paths, credentials, account details, explanations) → one numbered plain chat message; the user answers by number. AskUserQuestion's "Other" field drops typed text, so free text never goes there.

When a round needs both, ask the choices first: they decide which free-text items apply.

## Steps

### 1. Detect

Gather facts yourself before asking anything:

- Active OpenSpec changes: `openspec list` or `ls openspec/changes/` (excluding `archive/`).
- Default branch, current branch, `git merge-base`, uncommitted changes. On the default branch with a clean tree, ask the user for a commit range.
- App type(s) — Web, HTTP API, CLI — and likely run/build commands, from manifests and build files only. A library or SDK is out of scope: say so and suggest unit/integration tests instead.
- Kubernetes hosting hints (Helm charts, kustomize, k8s manifests) and `kubectl config current-context` plus its namespace.
- Available MCPs: a server is **available** when its tools are in this session (check with ToolSearch, e.g. `playwright`, `chrome-devtools`, `kubernetes`). `claude mcp list` shows servers configured but not yet loaded — those need a restart.

Done when every bullet has an answer or an explicit "not found".

### 2. Scout the surfaces

Dispatch an `Explore` subagent with the brief in [references/scout-prompt.md](references/scout-prompt.md), filling in the diff range. It returns a surface list tagged `frontend`, `backend-api`, `cli`, `infra`, `shared`.

If the scout flags a surface whose outside consumers it cannot determine (a changed endpoint, a shared package, a schema, an event), ask the user which other repos or apps consume it. Local paths they give go back to a second scout run. When the user has no idea either, scope stays on the current implementation and the report notes the unchecked consumers under **Not covered**.

Done when every surface has a tag and its consumers are either listed or explicitly unknown.

### 3. Build the test cases

Find the spec in this order:

1. Active OpenSpec change(s) — ask which one if several. Read its `proposal.md`, `design.md`, and every `specs/**/spec.md`.
2. Any spec, PRD, or issue the user points to (file path, or GitHub issue/PR via `gh`).
3. The current branch's PR description (`gh pr view`).
4. None found: ask the user what to test, write their answers as numbered WHEN/THEN cases, and have them confirm the list before going further.

Each OpenSpec `#### Scenario:` becomes exactly one **spec case** (ID `S<n>`, keeping its requirement name). Each surface from step 2 that no spec case exercises — including frontend consumers of a changed backend endpoint — becomes a **regression smoke** case (ID `R<n>`).

Classify every case:

- **Functional** — its outcome is something a user sees or does: a screen, a message, a command's output, a response an API caller receives.
- **Technical with a visible effect** — e.g. "an event is published to Kafka", and the scout's `user-visible-effects` show the new order appearing on the admin dashboard. Test that visible effect instead, and keep the original scenario alongside.
- **Technical, no visible effect** — e.g. "the row is written to the audit table", nothing a user sees depends on it. It is settled in step 5 as ⏭️ NOT RUN, "technical requirement, outside functional QA".

Write every functional or visible-effect case as a plain-language brief the non-developer tester can follow:

- **Do:** numbered steps in the UI or CLI. For an API case, the exact request command to send (e.g. `curl -sS -i -X POST <API base URL>/orders -H 'Content-Type: application/json' -d '{"items":[]}'`), with the base URL filled in at step 7.
- **Expect:** what the user should see, in plain words — "The order is rejected with a message saying at least one item is needed." Include an HTTP status only when the spec states one ("(error 400)").
- **Original scenario:** the spec's WHEN/THEN, kept for traceability.

A case that cannot be written as Do / Expect is technical — reclassify it.

Then annotate every case:

- **Runner:** `browser` if it needs the web UI, otherwise `api` (request or CLI).
- **Happy path:** per requirement, mark the one scenario describing its main flow succeeding — not an error, edge, or permission case.
- **Needs:** any precondition beyond one account with read access — a cluster change (pod restart, scale, config change), more users or roles, an admin action (e.g. revoking access), Write or Delete on app content, or real time passing.
- **Time-bound:** when a precondition needs real time (expiry, TTL, lifecycle rule, scheduled job), record the estimated wait, e.g. `~24 h`.

Record the **impact map** as you go: for each surface, its owning repo → feature and each consumer's repo → feature, with the case IDs that exercise it (`—` when nothing does, e.g. a consumer in an unknown repo).

Done when every scenario in the spec maps to one case ID with its classification, a Do / Expect brief (unless technical with no visible effect), and its annotations, and every impact-map row has case IDs or `—`.

### 4. Check MCPs for what the surfaces need

Only the tools the surface tags call for:

- `frontend` (including a UI that consumes a changed endpoint) → a browser MCP. Playwright MCP drives; Chrome DevTools MCP inspects console and network. Either alone is enough; note in the report what the missing one would have added.
- `backend-api`, `cli` → no MCP; tested through Bash (`curl`, the built binary).
- Target hosted on Kubernetes (from detection, or revealed in step 5) → Kubernetes MCP, read-only, used by you for pod health and logs.

For each missing MCP, give the user its guidance from [references/mcp-setup.md](references/mcp-setup.md) (install-guide link and required config) and ask: install and restart (then re-run `/hachi-qa`), or continue now with the listed cases marked ⛔ BLOCKED. Name the exact case IDs that would be blocked.

### 5. Setup round

Use detected values as defaults. Testing waits until every applicable item is answered.

**Choices** (AskUserQuestion):

1. **Scope:** full spec / happy paths + regression smoke / pick case IDs. Show the case count for each option.
2. **Target:** localhost or remote.
3. *Remote only:* allowed operations on app content — Read / Read+Write / Read+Write+Delete. For `prod`-looking targets, a separate warning and confirmation.
4. *Kubernetes only:* "Current context is `<ctx>`, namespace `<ns>` — correct?" If not, stop and tell the user to switch (`! kubectl config use-context <name>`), then re-detect. Announce any port-forward you will open.
5. *Time-bound cases in scope:* list them with their estimated waits; opt in or skip.
6. *Both runners in scope, with 5+ `api` cases:* "Parallel API/CLI tester — faster, more tokens." Default off.

**Free text** (one numbered chat message), including the full numbered case list with each case's runner, happy-path mark, and needs:

1. Picked case IDs (if scope is "pick").
2. Which spec / OpenSpec change, and the app type(s) affected — confirm the detection.
3. For each surface type in play: the **frontend URL**, the **API base URL**, the CLI build command.
4. How to run or access it. Localhost: a start command (you start it in the background and stop it at the end) or a URL (they run it; you connect). An app already listening on that port is reused.
5. Test credentials or accounts, if login is needed. Credentials never appear in the report or evidence.
6. Every case's **needs**, grouped by need: "S32, S37 need a second user — can you provide one?", "S4 needs a pod restart — not possible on a read-only cluster unless you do it yourself during the run."
7. *Time-bound cases opted in:* the longest wait you will allow, e.g. 30 min.

Then settle every case before any tester starts:

- Outside the chosen scope → ⏭️ NOT RUN, "out of selected scope".
- Technical with no visible effect → ⏭️ NOT RUN, "technical requirement, outside functional QA".
- A need the user could not meet → ⛔ BLOCKED, "needs <X>; not available at setup". These **pre-blocked** cases never reach a tester and skip the step-8 retry.
- Time-bound, not opted in or longer than the allowed wait → ⏭️ NOT RUN, "time-bound (~<wait>), not opted in" or "needs ~<wait>; consider shortening the TTL on the test instance".

Done when every case is either queued for a tester or settled with a status and reason.

### 6. Prepare the environment

- **Web/API on localhost with a start command:** run it in the background with its output redirected to a log file in a `mktemp -d` dir, poll until it responds, record the PID.
- **Kubernetes:** check the target's pods are ready (Kubernetes MCP, or read-only `kubectl`). Unhealthy pods → tell the user before testing; record the state for Technical observations.
- **CLI:** build into a fresh `mktemp -d` directory with the user's build command — never a global install (`go install`, `npm link`, …). Record the command and `git rev-parse HEAD`.
- **Port-forward:** `kubectl port-forward` in the background, record the PID.
- **Report paths:** `slug` = OpenSpec change name, else the branch name with `/` → `-`. Report at `qa-reports/<YYYY-MM-DD>-<slug>.md` under the project root; evidence in `qa-reports/<YYYY-MM-DD>-<slug>/`. If either exists, append `-2`, `-3`, … to both. Leave `.gitignore` alone.

### 7. Dispatch the tester(s)

Read [references/tester-prompt.md](references/tester-prompt.md) and send it as the brief to a fresh `general-purpose` subagent, filling every placeholder: the queued cases as Do / Expect briefs with their original scenarios (opted-in time-bound cases last, with the allowed wait), access details, granted permissions, evidence dir, progress file, test-data tag prefix, available MCPs. The brief carries no surface list, cluster details, or technical background.

- **One tester (default):** all queued cases, sequential. Evidence dir `qa-reports/<…>/`, progress file `progress.md`, tag prefix `hachi-qa`.
- **Parallel API/CLI tester (opted in):** dispatch two testers in the same message.
  - Web tester: `browser` cases; evidence dir `qa-reports/<…>/web/`, progress `progress-web.md`, tag prefix `hachi-qa-web`.
  - API tester: `api` cases; evidence dir `qa-reports/<…>/api/`, progress `progress-api.md`, tag prefix `hachi-qa-api`.

  Separate folders and tag prefixes keep each tester off the other's evidence and test data. Merge both result sets when they return.

While a tester runs, answer "is it stuck?" from its progress file: a `▶ running` line with no matching result line is the case in flight, and its timestamp says for how long.

### 8. Retry blocked cases once

Collect every ⛔ BLOCKED reason from the testers' returns — pre-blocked cases from step 5 excluded — ask the user about all of them in one round, then dispatch one fresh tester with only those cases and the new answers, appending to `progress.md`. One retry round; anything still blocked stays BLOCKED.

### 9. Collect logs and tear down

For every ❌ FAIL and ⛔ BLOCKED case (pre-blocked cases excluded), write `<evidence dir>/<ID>-logs.txt` covering that case's time window from the progress file, plus a minute either side:

- Server logs: pod logs of the target's workloads (Kubernetes MCP or read-only `kubectl logs --since-time`), or the local app's log file from step 6.
- The tester's `<ID>-console.txt` and `<ID>-network.txt`, if present.

Redact credentials and tokens. Note anything notable — errors, stack traces — for Technical observations; it does not change any status.

Then stop every background process you started (app, port-forward) by recorded PID. Test-data cleanup belongs to the testers (within the Delete grant); carry their leftover lists into the report.

### 10. Report

Write the report from [references/report-template.md](references/report-template.md). The verdict covers the **selected scope**: cases outside it do not lower it. Every section except Technical observations reads for a non-developer. Then reply in chat with this summary, in the same plain language:

1. The verdict line (with scope) and the status-count table.
2. A results table with every in-scope case, spec and smoke alike, and no evidence column:

   | Case | Requirement / Surface | Scenario | Status | Note |
   |---|---|---|---|---|
   | S4 | Export orders as CSV | Empty range yields header-only file | ❌ | 500 instead of header-only CSV |
   | R1 | `GET /api/orders` | Regression smoke | ✅ | |

   Note holds the one-line reason for anything not ✅; leave it blank for passes.
3. One line for out-of-scope cases: "<n> cases out of selected scope — see report".
4. The report path.

Done when every case ID from step 3 appears in the report with exactly one status (out-of-scope cases may be grouped into one row), every non-PASS in-scope case appears under **Not covered** or **Failures** with its reason, every FAIL and tester-BLOCKED case links its `<ID>-logs.txt`, every technical case with no visible effect appears under **Technical requirements not checked**, and every impact-map row with `—` appears under **Not covered**.
