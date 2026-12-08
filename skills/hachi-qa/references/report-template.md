# Report template

Write to `qa-reports/<YYYY-MM-DD>-<slug>.md` under the project root. Evidence links are relative to the report (`<YYYY-MM-DD>-<slug>/S3-after-submit.png`).

**Verdict**:
- ❌ **FAIL** — any case failed.
- ⚠️ **INCOMPLETE** — nothing failed, but at least one case is BLOCKED, NOT RUN, or UNTESTABLE.
- ✅ **PROVEN** — every case passed.

---

```markdown
# QA report: <slug>

**Verdict: <❌ FAIL | ⚠️ INCOMPLETE | ✅ PROVEN>** — <one sentence>

| ✅ Pass | ❌ Fail | ⛔ Blocked | ⏭️ Not run | ❔ Untestable | Total |
|---|---|---|---|---|---|
| n | n | n | n | n | n |

## Environment

- Date: <YYYY-MM-DD HH:MM>
- Commit: <sha> (<branch>), diff base <sha>
- Spec: <OpenSpec change name / doc / issue / user-provided cases>
- Target: <localhost | remote> — frontend <URL>, API <URL>
- Permissions on app content: <Read | Read+Write | Read+Write+Delete | all (localhost)>
- Kubernetes: context <ctx>, namespace <ns>, port-forwards <list> — or n/a
- CLI build: `<command>` → <binary path>
- MCPs used: <list>; missing: <list, with what that cost>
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

## Failures

### S<n> — <scenario title>
- **Expected:** <THEN>
- **Observed:** <what happened>
- **Repro:**
  1. …
- **Evidence:** <links>
- **Next step:** `/mattpocock-skills:diagnosing-bugs` with this repro.

## Regression smoke

Weaker evidence than spec coverage: these checks prove the surface still works at a basic level, not that it meets a spec.

| Case | Surface | Why checked | Status | Evidence |
|---|---|---|---|---|
| R1 | <surface> | <consumer of changed endpoint …> | ✅ | … |

## Not covered

| Item | Status | Reason / what would unblock it |
|---|---|---|
| S4 | ⛔ BLOCKED | <reason> |
| Automated test suites | ⏭️ NOT RUN | Out of scope for hachi-qa |
| <consumers of X> | ⏭️ NOT RUN | Consumers unknown; only current implementation tested |

## Spec gaps

- S<n>: <ambiguity and the interpretation tested>

## Leftover test data

- <what, where, identifier> — or "None"
```
