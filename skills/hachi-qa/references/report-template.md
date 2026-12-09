# Report template

Write to `qa-reports/<YYYY-MM-DD>-<slug>.md` under the project root. Evidence links are relative to the report (`<YYYY-MM-DD>-<slug>/S3-after-submit.png`).

**Verdict**, computed over the **selected scope** only — cases outside it do not lower it:
- ❌ **FAIL** — any in-scope case failed.
- ⚠️ **INCOMPLETE** — nothing failed, but at least one in-scope case is BLOCKED, NOT RUN, or UNTESTABLE.
- ✅ **PROVEN** — every in-scope case passed.

The verdict line always names the scope, e.g. `✅ PROVEN — scope: happy paths + smoke (14 of 53 cases)`. The status counts cover in-scope cases; out-of-scope cases appear as one grouped row under Not covered.

With a parallel API/CLI tester, evidence lives in `web/` and `api/` subfolders; link accordingly.

**Language:** every section except **Technical observations** is written for a non-developer — what was done, what was expected, what was seen. Keep stack traces, log lines, and internal names (topics, tables, classes) out of those sections; an HTTP status appears only when the spec itself states it. Technical detail lives one click away: each failed or blocked case links its `<ID>-logs.txt`, and Technical observations holds the full developer view.

---

```markdown
# QA report: <slug>

**Verdict: <❌ FAIL | ⚠️ INCOMPLETE | ✅ PROVEN>** — scope: <full spec | happy paths + smoke | picked IDs> (<n> of <total> cases) — <one sentence>

| ✅ Pass | ❌ Fail | ⛔ Blocked | ⏭️ Not run | ❔ Untestable | In scope |
|---|---|---|---|---|---|
| n | n | n | n | n | n |

## Environment

- Date: <YYYY-MM-DD HH:MM>, duration <h m>
- Scope: <full spec | happy paths + regression smoke | picked: S1, S3, …>
- Commit: <sha> (<branch>), diff base <sha>
- Spec: <OpenSpec change name / doc / issue / user-provided cases>
- Target: <localhost | remote> — frontend <URL>, API <URL>
- Permissions on app content: <Read | Read+Write | Read+Write+Delete | all (localhost)>
- Kubernetes: context <ctx>, namespace <ns>, port-forwards <list> — or n/a
- CLI build: `<command>` → <binary path>
- MCPs used: <list>; missing: <list, with what that cost>
- Testers: <one | web + parallel API/CLI>; progress log(s): <links>
- Time-bound cases: <opted in: S12 (allowed 30 min) | none>
- Retry round: <yes, cases … | no>

## Impact map

Every changed surface from the scout, everything affected by it, and what covered it. One row per affected repo → feature; Status is the worst status among its covering cases. A row with `—` in Covered by must also appear under Not covered.

| Changed surface | Change | Affected repo → feature | Covered by | Status |
|---|---|---|---|---|
| `GET /api/orders/export` | new | shop-api → export endpoint | S3, S4, S6 | ❌ (S4) |
| | | admin-web → Orders › Export button | S1, S2 | ✅ |
| Order date-range filter | modified | mobile-app → order history | — | ⏭️ not run (repo unknown) |

## Spec coverage

| Case | Requirement | Scenario | Status | Evidence |
|---|---|---|---|---|
| S1 | <requirement> | <scenario title> | ✅ | [screenshot](<dir>/S1-….png) |
| S9 | <requirement> | <technical scenario title> (checked via visible effect: <effect>) | ✅ | … |

## Failures

### S<n> — <scenario title>
- **Expected:** <Expect, plain language>
- **Seen:** <what happened, plain language>
- **Repro:**
  1. …
- **Evidence:** <screenshots / output>
- **Logs:** [<ID>-logs.txt](<dir>/<ID>-logs.txt) — server logs, console errors, and failed requests from this case's time window
- **Next step:** `/mattpocock-skills:diagnosing-bugs` with this repro and the logs.

## Regression smoke

Weaker evidence than spec coverage: these checks prove the surface still works at a basic level, not that it meets a spec.

| Case | Surface | Why checked | Status | Evidence |
|---|---|---|---|---|
| R1 | <surface> | <consumer of changed endpoint …> | ✅ | … |

## Not covered

| Item | Status | Reason / what would unblock it |
|---|---|---|
| S4 | ⛔ BLOCKED | <reason from the tester> — [logs](<dir>/S4-logs.txt) |
| S32, S37 | ⛔ BLOCKED | Needs a second user; not available at setup (pre-blocked, not attempted) |
| S12 | ⏭️ NOT RUN | Time-bound (~24 h), not opted in — consider shortening the TTL on the test instance |
| S5–S9, S14, … (39 cases) | ⏭️ NOT RUN | Out of selected scope (happy paths + smoke) |
| Automated test suites | ⏭️ NOT RUN | Out of scope for hachi-qa |
| <consumers of X> | ⏭️ NOT RUN | Consumers unknown; only current implementation tested |

### Technical requirements not checked

Functional QA cannot see these; they need developer tests.

| Case | Requirement | Scenario | Why |
|---|---|---|---|
| S21 | <requirement> | <e.g. "OrderCreated event is published"> | Technical requirement with no visible effect — outside functional QA |

## Spec gaps

- S<n>: <ambiguity and the interpretation tested>

## Technical observations

For developers. Signals collected during testing; none of them changed a case's status.

| Case | Observation | Evidence |
|---|---|---|
| S4 | <e.g. server error and stack trace in `shop-api` pod at 14:03:12> | [logs](<dir>/S4-logs.txt) |
| S7 | <e.g. console error on page load although the page looked right> | [console](<dir>/S7-console.txt) |

- Kubernetes pod health before testing: <all pods ready | issues>

## Leftover test data

- <what, where, identifier> — or "None"
```
