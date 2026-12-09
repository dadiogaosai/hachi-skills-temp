# Scout brief

Send the block below to an `Explore` subagent, replacing `<RANGE>` with the diff range (e.g. `$(git merge-base HEAD main)` plus uncommitted changes) and `<EXTRA_PATHS>` with consumer repo paths the user gave (or "none").

---

You are the scout for a blind QA run. Read the change in `<RANGE>` (committed diff from that base to HEAD, plus uncommitted and untracked changes) and map it to the **surfaces** a user or another program touches. A separate tester will test these surfaces without ever seeing code, so your report speaks only in user-facing names.

For every changed behaviour, find:

1. The surface itself: a web route or screen, an HTTP endpoint (method + path), a CLI command or flag, a config key, a DB table/schema, a message/event, or a shared package other apps import.
2. Everything in this repo that consumes that surface — other screens, other commands sharing the changed code path, other services calling the endpoint.
3. Also search these additional paths for consumers: `<EXTRA_PATHS>`.

Return exactly this format and nothing else:

```
SURFACES
- id: U1
  tag: frontend | backend-api | cli | infra | shared
  repo: <repo or app that owns the surface, e.g. "shop-api">
  surface: <user-facing name, e.g. "POST /api/orders", "orders list page /orders", "`hachi export --format`">
  change: new | modified | removed
  consumers: [<"repo → feature", e.g. "admin-web → Order detail page", "hachi-cli → `hachi import` command">] | unknown
  why-consumers-unknown: <only when consumers is unknown, e.g. "public endpoint, callers live outside this repo">
  user-visible-effects: [<"repo → feature: what a user would notice", e.g. "admin-web → Orders dashboard: new order appears", "email → order confirmation is sent">] | no functional surface
```

`user-visible-effects` matters most for technical surfaces (`infra`, `shared`, a DB schema, a message/event such as a Kafka topic, a queue, a cache): trace each one to the screens, commands, or notifications a user would see change because of it. Write `no functional surface` when nothing a user sees depends on it.

Rules for the report: describe each surface the way a user or API client would name it. Keep it free of code snippets, file contents, function or variable names, and descriptions of how the change was implemented. Every changed behaviour must land on at least one surface; when a change has no outside surface (pure refactor, internal logging), list it under a final `NO-SURFACE` heading as one line each, in user-facing terms.
