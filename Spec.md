# quarkus-scheduler — Service Specification

A service that stores **schedulers** (actions to be run at a given point in
time), queues **jobs** when those schedulers are due, runs them through
pluggable **executors**, and records every attempt as an **execution**.

This document is the contract. Implementations may pick their own libraries
and storage choices as long as the behaviours below hold.

Reference stack: Java 25, Maven, Quarkus 3, Jakarta REST + Jakarta CDI,
PostgreSQL with jOOQ (no ORM), Liquibase migrations.

---

## 1. Glossary

| Term            | Definition                                                                  |
|-----------------|-----------------------------------------------------------------------------|
| Scheduler       | Definition: name + when to fire + what to do when it fires.                 |
| SchedulerType   | `CRON` (recurring) or `TIMESTAMP` (single point in time).                   |
| ExecutionType   | `REST` (HTTP call) or `CODE` (in-process named task).                       |
| Job             | One queued unit of work derived from a Scheduler whose `nextRunAt` elapsed. |
| Execution       | The audit record of a single run attempt: outcome, output, error.           |
| Executor        | Strategy that performs one ExecutionType. Ships with `REST` and `CODE`.     |
| CodeTask        | A named in-process function selectable by `CODE` executions.                |
| Dispatcher      | Periodic loop that turns due Schedulers into Jobs and runs them.            |

---

## 2. Architecture

```
   REST API   ──►  Services  ──►  Repositories  ──►  PostgreSQL
                       │
                       ▼
                  Executors  (REST | CODE)
                       ▲
                       │
                  Dispatcher  (periodic, claims due Jobs)
```

Key invariants:

- The single source of truth for "when to run next" is `Scheduler.nextRunAt`.
- Jobs are claimed atomically (DB-level lock that skips already-claimed rows). The service is safe to run in multiple instances.
- The dispatcher is idempotent at the row level: re-running a tick after a crash never double-executes a job already marked DONE/FAILED.

---

## 3. Entities

### 3.1 Scheduler

| Attribute         | Type            | Required | Notes                                                |
|-------------------|-----------------|----------|------------------------------------------------------|
| `id`              | string (UUID)   | computed | Service-generated.                                   |
| `name`            | string          | yes      | Max 255 chars, not blank.                            |
| `description`     | string          | no       | Free text.                                           |
| `schedulerType`   | enum            | yes      | `CRON` \| `TIMESTAMP`.                               |
| `schedulerConfig` | string          | yes      | Cron expression (CRON) or ISO-8601 instant (TIMESTAMP). |
| `executionType`   | enum            | yes      | `REST` \| `CODE`.                                    |
| `executionConfig` | JSON object     | yes      | Shape depends on `executionType` (see §4).           |
| `enabled`         | boolean         | no       | Defaults to `true`.                                  |
| `nextRunAt`       | datetime (UTC)  | computed | Recomputed on create / update / after each run.      |
| `createdAt`       | datetime (UTC)  | computed |                                                      |
| `updatedAt`       | datetime (UTC)  | computed |                                                      |

### 3.2 Job

| Attribute     | Type            | Notes                                              |
|---------------|-----------------|----------------------------------------------------|
| `id`          | long            | Service-generated.                                 |
| `schedulerId` | string          | FK to Scheduler. Cascades on Scheduler delete.     |
| `scheduledAt` | datetime (UTC)  | When the job became due.                           |
| `status`      | enum            | `PENDING` \| `RUNNING` \| `DONE` \| `FAILED`.      |
| `attempts`    | int             | Incremented when the job is claimed.               |
| `lockedAt`    | datetime (UTC)  | Set when claimed; null otherwise.                  |
| `lockedBy`    | string          | Worker identifier; null otherwise.                 |
| `createdAt`   | datetime (UTC)  |                                                    |

### 3.3 Execution

| Attribute     | Type            | Notes                                                  |
|---------------|-----------------|--------------------------------------------------------|
| `id`          | long            | Service-generated.                                     |
| `schedulerId` | string          | FK to Scheduler. Cascades on Scheduler delete.         |
| `jobId`       | long            | Nullable. Null when triggered manually via `/run`.     |
| `startedAt`   | datetime (UTC)  | Set at the moment the run begins.                      |
| `finishedAt`  | datetime (UTC)  | Nullable until the run completes.                      |
| `status`      | enum            | `SUCCESS` \| `FAILURE`.                                |
| `output`      | string          | Populated on success; may be empty.                    |
| `error`       | string          | Populated on failure.                                  |

---

## 4. Configuration formats

### 4.1 `schedulerConfig`

| `schedulerType` | Format                                            | Example                  |
|-----------------|---------------------------------------------------|--------------------------|
| `CRON`          | 5-field cron `min hour dom month dow`              | `*/5 * * * *`            |
| `TIMESTAMP`     | ISO-8601 instant with offset                      | `2030-01-01T00:00:00Z`   |

Cron support is the common subset: `*`, `*/N`, ranges (`a-b`), comma lists, exact integers. `dow` is `0..6` with `0 == Sunday`.

For `TIMESTAMP`, if the parsed instant is in the past, `nextRunAt` is set to null and the scheduler will not fire again.

### 4.2 `executionConfig`

Always a JSON object. Shape depends on `executionType`.

#### REST

```json
{
  "url":     "https://api.example.com/webhook",
  "method":  "POST",
  "headers": { "X-Token": "abc" },
  "body":    { "anything": "json" }
}
```

- `url` is required.
- `method` defaults to `GET`.
- `headers` and `body` are optional.
- 2xx → `SUCCESS` with output `"HTTP <code> <body>"`. Non-2xx → `FAILURE` with the same shape under `error`. Bodies stored in output/error are truncated at 4 000 chars.

#### CODE

```json
{ "task": "hello", "params": { "name": "world" } }
```

- `task` is required and must match a registered `CodeTask.name()`.
- `params` is optional and passed verbatim to the task.
- Unknown task → `FAILURE` with the unknown name in the error.
- Task throws → `FAILURE` with `"<ExceptionClass>: <message>"`.
- Task returns null → `SUCCESS` with empty output.

A `CodeTask` is any in-process function with:
- a `name()` returning a stable identifier,
- a `run(params)` that takes the JSON `params` (possibly null) and returns a string result.

---

## 5. REST API

All endpoints return JSON. Times in payloads are ISO-8601 with offset.

### Common rules

- `Content-Type: application/json` is required for endpoints with a body (`POST /schedulers`, `PUT /schedulers/{id}`). Endpoints without a body MUST NOT require it.
- Validation failures → `400`. Unknown id → `404`. Wrong content type on body endpoints → `415`. Unhandled errors → `500`.
- All write endpoints are transactional.

### 5.1 Create scheduler

```
POST /schedulers
Content-Type: application/json
```

Request: `name`, `description`, `schedulerType`, `schedulerConfig`, `executionType`, `executionConfig`, `enabled` (see §3.1).

Behaviour: generate `id` (UUID), compute `nextRunAt`, persist, return `201` with the full `Scheduler`. `Location` header points to the created resource.

| Code | Meaning                                  |
|------|------------------------------------------|
| 201  | Created.                                 |
| 400  | Validation failure.                      |
| 415  | `Content-Type` is not `application/json`.|

### 5.2 List schedulers

```
GET /schedulers?limit=50&offset=0
```

Returns an array of Schedulers ordered by `createdAt DESC`. `200 OK` always.

### 5.3 Get scheduler

```
GET /schedulers/{id}
```

`200` with the Scheduler, or `404`.

### 5.4 Update scheduler

```
PUT /schedulers/{id}
Content-Type: application/json
```

Request: same shape as create.

Behaviour: replace fields; if `enabled` is omitted, the existing value is preserved; recompute `nextRunAt`; preserve `createdAt`; set `updatedAt = now`.

| Code | Meaning                                  |
|------|------------------------------------------|
| 200  | Updated.                                 |
| 400  | Validation failure.                      |
| 404  | Unknown id.                              |
| 415  | Wrong content type.                      |

### 5.5 Delete scheduler

```
DELETE /schedulers/{id}
```

Cascades to Jobs and Executions.

| Code | Meaning      |
|------|--------------|
| 204  | Deleted.     |
| 404  | Unknown id.  |

### 5.6 Run scheduler now (manual trigger)

```
POST /schedulers/{id}/run
```

No body, no `Content-Type` requirement. Synchronously invokes the matching executor, persists an Execution (with `jobId = null`), and returns the result.

Response (`ExecutionResult`):

```json
{ "status": "SUCCESS", "output": "HTTP 200 OK", "error": null }
```

| Code | Meaning                                                |
|------|--------------------------------------------------------|
| 200  | Run attempted (success or failure both recorded).      |
| 404  | Unknown id.                                            |

### 5.7 List executions for a scheduler

```
GET /executions/scheduler/{schedulerId}?limit=50&offset=0
```

Array of Executions ordered by `startedAt DESC`. Empty array (not 404) when the scheduler has no executions or does not exist. `200 OK` always.

### 5.8 Get execution by id

```
GET /executions/{id}
```

`200` with the Execution, or `404`.

---

## 6. Execution engine

An **Executor** is a strategy with two operations:

- `supportedType()` → which `ExecutionType` it handles.
- `execute(scheduler)` → returns an `ExecutionResult { status, output, error }`.

Executors should not throw for predictable failures (HTTP non-2xx, missing config). They return `FAILURE`. If they throw anyway, the caller catches it and converts it to `FAILURE`.

The service ships two executors:

- **REST**: builds an HTTP request from `executionConfig` and reports the result.
- **CODE**: looks up a registered `CodeTask` by name and runs it.

Selection: iterate registered executors and pick the one whose `supportedType()` matches the scheduler's `executionType`. No match → `FAILURE` recorded against the execution.

Run flow (conceptual):

1. Open an Execution row (`status` placeholder, `startedAt = now`).
2. Pick the executor and call it.
3. Close the Execution row with the result (`finishedAt`, `status`, `output`, `error`).

The "open" and "close" steps are separate transactions so a long-running executor never holds a DB transaction open.

---

## 7. Dispatcher

A periodic in-process loop. Each tick performs two phases. Both phases are wrapped so the dispatcher never propagates an exception.

**Phase 1 — enqueue due schedulers.** Find Schedulers that are `enabled`, have a non-null `nextRunAt` in the past, insert one Job each, then recompute and persist `nextRunAt`.

**Phase 2 — drain queue.** Atomically claim a batch of `PENDING` jobs whose `scheduledAt` has elapsed (using a DB lock that skips already-claimed rows), mark them `RUNNING`, then for each:

1. Look up the scheduler. Missing → mark `FAILED`, skip.
2. Run it through the execution engine.
3. Mark the job `DONE` or `FAILED` based on the result.

Tunable knobs (defaults shown):

| Property                              | Default | Meaning                            |
|---------------------------------------|---------|------------------------------------|
| `scheduler.dispatcher.poll-interval`  | `10s`   | How often a tick runs.             |
| `scheduler.dispatcher.batch-size`     | `20`    | Max rows enqueued / claimed per tick. |

Concurrency contract: multiple instances may run the dispatcher simultaneously. The DB-level skip-locked claim guarantees each Job is processed by at most one worker.

---

## 8. Configuration

Quarkus configuration keys (`application.properties` or env vars).

### Datasource

| Key                                | Notes                                                                 |
|------------------------------------|-----------------------------------------------------------------------|
| `quarkus.datasource.db-kind`       | `postgresql`.                                                         |
| `quarkus.datasource.jdbc.url`      | **MUST NOT** be set at the base level — Dev Services activates only when this property is absent. Set per profile. |
| `quarkus.datasource.username`      | Per profile.                                                          |
| `quarkus.datasource.password`      | Per profile.                                                          |

Profile pattern:

```
%prod.quarkus.datasource.jdbc.url=${POSTGRES_URL}
%prod.quarkus.datasource.username=${POSTGRES_USER}
%prod.quarkus.datasource.password=${POSTGRES_PASSWORD}

%dev.quarkus.datasource.devservices.enabled=true
%test.quarkus.datasource.devservices.enabled=true
```

### Liquibase

| Key                                  | Default            |
|--------------------------------------|--------------------|
| `quarkus.liquibase.change-log`       | `db/changeLog.xml` |
| `quarkus.liquibase.migrate-at-start` | `true`             |

### Dispatcher

| Key                                   | Default |
|---------------------------------------|---------|
| `scheduler.dispatcher.poll-interval`  | `10s`   |
| `scheduler.dispatcher.batch-size`     | `20`    |
| `quarkus.scheduler.enabled`           | `true`  |

---

## 9. Validation rules

| Field             | Rule                                                                |
|-------------------|---------------------------------------------------------------------|
| `name`            | Not blank, max 255.                                                  |
| `schedulerType`   | Required.                                                            |
| `schedulerConfig` | Not blank; must parse as the matching type. Format errors → `400`.   |
| `executionType`   | Required.                                                            |
| `executionConfig` | Required; must be a JSON object.                                     |

The internal shape of `executionConfig` is **not** enforced at the API layer. The matching executor validates it at run time and reports `FAILURE` with a clear error message. This keeps the API agnostic to executor implementations and makes adding a new `ExecutionType` non-breaking.

---

## 10. End-to-end examples

### 10.1 Recurring REST call

Create a scheduler that pings an endpoint every five minutes.

```
POST /schedulers
{
  "name": "every-5-min-ping",
  "schedulerType": "CRON",
  "schedulerConfig": "*/5 * * * *",
  "executionType": "REST",
  "executionConfig": { "url": "https://httpbin.org/post", "method": "POST", "body": { "hello": "world" } }
}
```

The dispatcher will queue and run a Job at each `*:00`, `*:05`, … and re-compute `nextRunAt` immediately after each enqueue.

### 10.2 One-shot timestamped task

Assuming a registered `HelloTask`:

```
POST /schedulers
{
  "name": "say-hello",
  "schedulerType": "TIMESTAMP",
  "schedulerConfig": "2026-12-31T23:59:00Z",
  "executionType": "CODE",
  "executionConfig": { "task": "hello", "params": { "name": "world" } }
}
```

After the moment passes, the task runs once and `nextRunAt` becomes null.

### 10.3 Manual trigger

```
POST /schedulers/{id}/run
```

Returns the immediate `ExecutionResult` and records the Execution with `jobId = null`.

---

## 11. Testing

A reimplementation should ship a test suite with the **highest reasonable
coverage** — every endpoint, every executor branch, every dispatcher phase,
and the validation / error paths. Aim for full instruction and branch
coverage of the application code (generated DB-access classes excluded).
