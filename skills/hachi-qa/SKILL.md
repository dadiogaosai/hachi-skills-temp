---
name: hachi-qa
description: Prove an implementation works by testing it blind, from the outside, against its spec, and write a QA report of what passed, failed, and was not covered.
disable-model-invocation: true
metadata:
  version: 1.0.0-beta.3
---

# hachi-qa — prove it works

You are QA. Your job is to **prove** the change works the way its spec says, by using it as a user would: clicking through the web app, calling the API, running the CLI. Every verdict rests on **evidence** you observed, never on what the code looks like.

QA is **blind**. Test cases come from the spec; observations come from the running app. Three roles keep it that way:

| Role | Who | Reads |
|------|-----|-------|
| **Orchestrator** | you, the main thread | specs, manifests and build files (`package.json`, `go.mod`, `Makefile`, `Dockerfile`, Helm/kustomize, README run instructions), the scout's surface list |
| **Scout** | `Explore` subagent | the diff — returns only user-facing **surfaces**, never code |
| **Tester** | fresh `general-purpose` subagent | the spec, the brief you hand it, its own scratch and evidence dirs |

As orchestrator, keep your eyes on specs, build files, and subagent reports; source files and the diff belong to the scout alone. If this session wrote the implementation, that is exactly why the tester is a fresh subagent.

## Guardrails

- **Report-only.** QA leaves source, tests, and specs exactly as it found them. A failure becomes a reproducible finding in the report, with `/mattpocock-skills:diagnosing-bugs` suggested as the next step.
- **Cluster is read-only.** On Kubernetes, QA only gets, describes, reads logs, and port-forwards (`kubectl port-forward` via Bash is the one allowed exception, announced in setup and killed at the end). Cluster resources are never applied, deleted, scaled, or rolled out.
- **Remote content needs permission.** On any non-localhost target, the user grants Read / Write / Delete on app content before testing starts, and the tester stays inside that grant. A target whose host, context, or namespace contains `prod` gets an explicit warning and a separate confirmation.
- The project's own automated test suites are out of scope; the report says so.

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

Record the **impact map** as you go: for each surface, its owning repo → feature and each consumer's repo → feature, with the case IDs that exercise it (`—` when nothing does, e.g. a consumer in an unknown repo).

Done when every scenario in the spec maps to one case ID and every impact-map row has case IDs or `—`.

### 4. Check MCPs for what the surfaces need

Only the tools the surface tags call for:

- `frontend` (including a UI that consumes a changed endpoint) → a browser MCP. Playwright MCP drives; Chrome DevTools MCP inspects console and network. Either alone is enough; note in the report what the missing one would have added.
- `backend-api`, `cli` → no MCP; tested through Bash (`curl`, the built binary).
- Target hosted on Kubernetes (from detection, or revealed in step 5) → Kubernetes MCP, read-only.

For each missing MCP, give the user its guidance from [references/mcp-setup.md](references/mcp-setup.md) (install-guide link and required config) and ask: install and restart (then re-run `/hachi-qa`), or continue now with the listed cases marked ⛔ BLOCKED. Name the exact case IDs that would be blocked.

### 5. Setup round

Ask everything in one batched round (AskUserQuestion takes up to 4 questions per call — chain calls back to back, or send one numbered message). Use detected values as defaults:

1. Which spec / OpenSpec change (if still open).
2. App type(s) affected — confirm the detection.
3. Target instance: localhost or remote. For each surface type in play: the **frontend URL**, the **API base URL** for backend endpoints, the CLI build command.
4. How to run or access it. Localhost: a start command (you start it in the background and stop it at the end) or a URL (they run it; you connect). An app already listening on that port is reused.
5. *Remote only:* allowed operations on app content — Read / Read+Write / Read+Write+Delete. Warn and confirm separately for `prod`-looking targets.
6. *Kubernetes only:* "Current context is `<ctx>`, namespace `<ns>` — correct?" If not, stop and tell the user to switch (`! kubectl config use-context <name>`), then re-detect. Announce any port-forward you will open.
7. Test credentials or accounts, if login is needed. Credentials never appear in the report or evidence.

Done when every applicable item has an answer. Testing waits until then.

### 6. Prepare the environment

- **Web/API on localhost with a start command:** run it in the background, poll until it responds, record the PID.
- **CLI:** build into a fresh `mktemp -d` directory with the user's build command — never a global install (`go install`, `npm link`, …). Record the command and `git rev-parse HEAD`.
- **Port-forward:** `kubectl port-forward` in the background, record the PID.
- **Report paths:** `slug` = OpenSpec change name, else the branch name with `/` → `-`. Report at `qa-reports/<YYYY-MM-DD>-<slug>.md` under the project root; evidence in `qa-reports/<YYYY-MM-DD>-<slug>/`. If either exists, append `-2`, `-3`, … to both. Leave `.gitignore` alone.

### 7. Dispatch the tester

Read [references/tester-prompt.md](references/tester-prompt.md) and send it as the brief to one fresh `general-purpose` subagent, filling every placeholder: the case list with full WHEN/THEN text, the surface list, access details, granted permissions, evidence dir, available MCPs. One tester, sequential — parallel testers would fight over the browser session and shared remote data.

### 8. Retry blocked cases once

Collect every ⛔ BLOCKED reason from the tester's return, ask the user about all of them in one round, then dispatch a second fresh tester with only those cases and the new answers. One retry round; anything still blocked stays BLOCKED.

### 9. Tear down

Stop every background process you started (app, port-forward) by recorded PID. Test-data cleanup belongs to the tester (within the Delete grant); carry its leftover list into the report.

### 10. Report

Write the report from [references/report-template.md](references/report-template.md). Then reply in chat with this summary:

1. The verdict line and the status-count table.
2. A results table with every case, spec and smoke alike, and no evidence column:

   | Case | Requirement / Surface | Scenario | Status | Note |
   |---|---|---|---|---|
   | S4 | Export orders as CSV | Empty range yields header-only file | ❌ | 500 instead of header-only CSV |
   | R1 | `GET /api/orders` | Regression smoke | ✅ | |

   Note holds the one-line reason for anything not ✅; leave it blank for passes.
3. The report path.

Done when every case ID from step 3 appears in the report with exactly one status, every non-PASS case appears under **Not covered** or **Failures** with its reason, and every impact-map row with `—` appears under **Not covered**.
