---
plan_id: 001-persistent-tasks-in-postgres-with-web-ui
spec: 001-persistent-tasks-in-postgres-with-web-ui
feature: Persistent tasks in Postgres with web UI to view and create tasks
gitops_app: ika100-demo/taskboard39-gitops
status: draft
repos:
  - id: taskboard39-gitops
    shape: gitops-app
    summary: Declare the tasks database and wire the Task API and the website to it
    acs: [AC-001.1, AC-001.4, AC-001.5]
    criteria:
      - "Given the rendered dev overlay, when Argo reconciles it, then a Postgres database exists for taskboard39 and the taskboard39-api Deployment receives DATABASE_URL and PG* from its generated Secret (system AC-001.1)"
      - "Given the rendered dev overlay, when taskboard39-web starts, then its environment holds TASK_API_URL=http://taskboard39-api and no database variables (system AC-001.4, AC-001.5)"
    order: before-merge
    gitops:
      - {resource: postgres}
      - {uses: postgres, component: taskboard39-api}
      - {env: {TASK_API_URL: 'http://taskboard39-api'}, component: taskboard39-web}
    depends_on: []
    done: false
  - id: taskboard39-api
    shape: service-python
    summary: Store tasks in Postgres so they survive restarts and are shared by every instance
    acs: [AC-001.1, AC-001.2, AC-001.3]
    criteria:
      - "Given a task created with POST /tasks {\"title\": \"Buy milk\", \"due_date\": \"2027-01-15\"}, when the API process is stopped and a new one is started against the same database (DATABASE_URL), then GET /tasks returns that task exactly once with the same id, title and due_date (system AC-001.1)"
      - "Given two API instances using the same database, when a task is created through one of them, then GET /tasks on the other returns it exactly once (system AC-001.1)"
      - "Given an empty database, when a client sends GET /tasks, then the response is 200 with [] (system AC-001.2) (replaces AC-001.5)"
      - "Given the database-backed API, when clients create and list tasks, then POST /tasks answers 201 with a server-assigned non-empty string id, the trimmed title and due_date (null when omitted), two tasks with equal content get different ids, and GET /tasks answers 200 with every task in creation order, oldest first, even for tasks created in the same millisecond (system AC-001.2)"
      - "Given a POST /tasks whose title is missing, not a string, empty, only whitespace or longer than 200 characters, or whose due_date is not a YYYY-MM-DD calendar date, when it is sent, then the response is 422 with a detail entry whose loc is [\"body\", \"title\"] or [\"body\", \"due_date\"], and no row is written (system AC-001.2)"
      - "Given the database is unreachable (also at startup), when a client sends GET /tasks or POST /tasks, then the response is 503 with {\"detail\": \"Database unavailable\"} within 5 seconds, no task is created, GET /ready answers 503 and GET /health stays 200 (system AC-001.3)"
      - "Given the database was unreachable and is reachable again, when a client sends GET /tasks, POST /tasks and GET /ready without the API being restarted, then they answer 200, 201 and 200, and the tasks table exists (created by the API if missing) (system AC-001.3)"
    arguments: |
      Read DATABASE_URL (injected by the platform's `uses: [postgres]`); create the schema at startup idempotently and
      again lazily when the first start found no database. Replace the in-memory TaskStore behind get_task_store.
      Order by a database-assigned sequence, not by timestamp. Keep the existing smoke tests; the write smoke stays dev-only.
    depends_on: []
    done: false
  - id: taskboard39-web
    shape: web-nextjs
    summary: Start page that lists tasks and creates a task through the Task API
    acs: [AC-001.4, AC-001.5, AC-001.6, AC-001.7]
    criteria:
      - "Given the Task API's GET /tasks answers 200 with tasks, when a user opens /, then the page shows one entry per task in the order of the response (oldest first), each with its title and its due_date as YYYY-MM-DD or the text \"No due date\" when due_date is null (system AC-001.4)"
      - "Given the Task API's GET /tasks answers 200 with [], when a user opens /, then the page shows the text \"No tasks yet\" (system AC-001.4)"
      - "Given the start page, when the user enters the title \"Water plants\" and the due date 2027-03-01 and submits the form, then POST /tasks is sent to TASK_API_URL with {\"title\": \"Water plants\", \"due_date\": \"2027-03-01\"}, and on 201 the task appears in the list without a manual reload and both fields are emptied; an empty due date field sends due_date null (system AC-001.5)"
      - "Given the start page, when the user submits a title that is empty, only whitespace or longer than 200 characters after trimming, then an error message is shown next to the title field, the entered values stay in the form and no POST /tasks is sent (system AC-001.6)"
      - "Given the Task API answers POST /tasks with 422 and a detail entry whose loc ends in \"title\" (or \"due_date\"), when the form is submitted, then that entry's msg is shown next to that field and the entered values stay in the form (system AC-001.6)"
      - "Given the Task API is unreachable, slower than 5 seconds or answers GET /tasks with anything but 200 and a JSON array, when a user opens /, then the page shows \"Tasks could not be loaded\" instead of the list (system AC-001.7)"
      - "Given the Task API is unreachable, slower than 5 seconds or answers POST /tasks with a response the contract does not list (such as 503), when the user submits the form, then the message \"Task could not be saved\" is shown and the entered values stay in the form (system AC-001.7)"
    arguments: |
      The browser never calls the API directly: the page loads tasks server-side and the form submits through a server
      action or route handler that calls TASK_API_URL (cluster-internal). Document TASK_API_URL in docs/env-vars.md.
    depends_on: []
    done: false
gitops_pin: []
---

## taskboard39-gitops — Declare the tasks database and wire the Task API and the website to it

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.4, AC-001.5 · **Depends on:** []

The system has no database yet (A1: one Postgres used only by the Task API). This entry adds the `postgres` resource,
gives `taskboard39-api` `uses: [postgres]` (DATABASE_URL and PG* from the CloudNativePG Secret) and gives
`taskboard39-web` `TASK_API_URL=http://taskboard39-api`, the Service of the API in the same namespace. Both components are
already exposed in dev; nothing else changes. It owns the infrastructure part of AC-001.1 (a database outliving the pods)
and the wiring part of AC-001.4/AC-001.5 (the website reaching the API). It lands before the component builds merge, so
the API's first database-backed image starts with DATABASE_URL set.

## taskboard39-api — Store tasks in Postgres so they survive restarts and are shared by every instance

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3 · **Depends on:** []

The API keeps tasks in process memory. It replaces the store with Postgres (AC-001.1), keeps its existing HTTP contract
unchanged as a guard (AC-001.2; the only existing criterion that changes is AC-001.5, "no task since start" becoming
"empty database"), and handles a database outage with `503`, a not-ready `/ready` and automatic reconnection
(AC-001.3, A6). It is the provider of every shared rule below. It already lists tasks in memory with Pydantic's 422 body,
so the contract keeps that body exactly.

## taskboard39-web — Start page that lists tasks and creates a task through the Task API

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.7 · **Depends on:** []

The website is the bare template. It gets the start page `/` with the list and the create form (A4), the same title
check as the API before sending (A5), and the two failure messages (A8). It talks only to the Task API (A1), server-side
through `TASK_API_URL`, because the API Service is cluster-internal. When the API answers `422`, the website shows the
`msg` of the matching `detail` entry at the field. It needs no build dependency on the API: the contract below is all
it uses, and the existing endpoints are unchanged.

## Contract

Provider: `taskboard39-api`. Consumer: `taskboard39-web` (server-side, base URL from `TASK_API_URL`, e.g.
`http://taskboard39-api`). JSON in and out, no authentication (A3, API spec 001 A8). The endpoints are those of
taskboard39-api spec 001, unchanged; only `503` and the readiness behaviour are new.

### `POST /tasks`

Request body:

| Field | Type | Rule |
|---|---|---|
| `title` | string, required | JSON string only; trimmed; 1..200 characters after trimming; stored and returned trimmed |
| `due_date` | string or null, optional | `YYYY-MM-DD`, a real calendar date (`2027-02-30` rejected); past dates allowed; absent = `null` |

Other fields (such as `id`) are ignored.

Responses:

- `201` `{"id": "<non-empty string>", "title": "<trimmed>", "due_date": "YYYY-MM-DD" | null}`; the task is stored.
- `422` invalid input, FastAPI's standard body (see Errors); nothing is stored.
- `503` `{"detail": "Database unavailable"}` when the database cannot be reached; nothing is stored.

### `GET /tasks`

- `200` JSON array of `{"id", "title", "due_date"}`, every stored task exactly once, in creation order (oldest first),
  `[]` when none; no cap, no pagination (A7).
- `503` `{"detail": "Database unavailable"}` when the database cannot be reached.

### Probes

- `GET /health` → `200` while the process runs, independent of the database.
- `GET /ready` → `200 {"status": "ready"}` when a `SELECT 1` on the database succeeds within 2 s, else
  `503 {"status": "not ready"}`. Kubernetes then takes the pod out of the Service; it comes back by itself.

### Rules

```yaml
rules:
  - id: missing
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    provider: taskboard39-api
    consumers: [taskboard39-web]
  - id: string_too_short
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    provider: taskboard39-api
    consumers: [taskboard39-web]
  - id: string_too_long
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    provider: taskboard39-api
    consumers: [taskboard39-web]
```

The rule ids are the Pydantic error `type` values the API returns for each violation, so that the provider check can
match `detail[].type` against them.

Rules no tool checks:

- Lengths count characters after trimming leading and trailing whitespace: a title of only whitespace is too short
  (`string_too_short`) on both sides.
- `due_date`, when present and not null, is a string `YYYY-MM-DD` that is a real calendar date. The website's date
  input only produces such values or empty (sent as `null`), so it does no own date check; an API `422` naming
  `due_date` is shown at the due date field.
- The website sends `title` as typed (the API trims) and shows the trimmed title the API returns.

### Errors

```yaml
errors:
  status: 422
  body:
    list: detail
    field: loc
    rule: type
    message: msg
  unlisted:
    message: "Task could not be saved"
```

The `422` body is `{"detail": [{"type": "...", "loc": ["body", "<field>"], "msg": "...", "input": ...}]}`. `loc` is a
path; the field is its last element. The website treats an entry as naming a field when `loc` equals the field name or
is a path ending in it, and shows that entry's `msg` next to the field (title or due date), keeping the entered values.
An entry with `loc: ["body"]` (a body that is not an object) counts as unlisted.

Any other response to `POST /tasks` (`503`, any other status, a body that is not JSON, a timeout or a refused
connection) is unlisted: the website shows "Task could not be saved" at the form and keeps the entered values. Any
response to `GET /tasks` other than `200` with a JSON array, a timeout or a refused connection makes the start page
show "Tasks could not be loaded" instead of the list (AC-001.7).

### Timeouts

- Website → `GET /tasks`: 5 s total. On timeout or refused connection the page shows "Tasks could not be loaded";
  no retry within the request; the next page load tries again.
- Website → `POST /tasks`: 5 s total. On timeout or refused connection the form shows "Task could not be saved" and
  keeps its values; never retried automatically (a retry could create the task twice).
- API → Postgres: connect timeout 3 s, statement timeout 3 s, so that `GET /tasks` and `POST /tasks` answer `503`
  within 5 s when the database is down or slow. The connection pool discards broken connections and opens new ones on
  the next request, so the API recovers without a restart (AC-001.3). At startup an unreachable database does not stop
  the process: it starts, `/ready` answers `503`, and the schema is created on the first successful connection.
- API `/ready` → Postgres: 2 s.

## gitops-app PR

The compose PR of `/system:ship` carries this entry's operations (resource `postgres`, `uses: postgres` for
taskboard39-api, `TASK_API_URL` for taskboard39-web) together with the dev pins of both builds; no separate pin step is
planned (`gitops_pin: []`), because both components run only in dev and promotion to staging/prod is a non-goal.

After Argo reconciles dev, verify: the CloudNativePG cluster is healthy; the taskboard39-api pod has DATABASE_URL and is
ready; `POST /tasks` then a rollout restart of taskboard39-api still lists the task (AC-001.1);
`http://taskboard39-web.taskboard39-dev.localhost:8088/` shows the list and creates a task; both repos' smoke runs pass.
