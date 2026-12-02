# Rule and scenario format

MockReplay stores plain JSON. The same shape is used in `chrome.storage.local`,
in the side panel, and in an exported file. This document is the reference for
hand-editing or generating that file.

## Bundle

```json
{
  "format": "mockreplay.rules",
  "version": 1,
  "app": "MockReplay",
  "exportedAt": "2026-12-02T13:00:00.000Z",
  "rules": [ /* Rule[] */ ],
  "scenarios": [ /* Scenario[] */ ]
}
```

- `format` must be `mockreplay.rules` when present.
- `version` must be `<= 1`. A newer file is refused with a clear message.
- A bare array of rules is accepted for convenience (with a warning).
- Importing merges by `id`; an existing rule with the same id is replaced.
  “Replace all” drops every rule first but keeps built-in scenarios.
- The licence key is never part of an export.

## Rule

```json
{
  "id": "rule_m3k2a1",
  "name": "Users list returns 200",
  "enabled": true,
  "notes": "Used by the dashboard test",
  "match": {
    "url": "*/v1/users*",
    "urlType": "glob",
    "method": "GET",
    "graphql": { "operationName": "", "queryContains": "" },
    "body": { "path": "", "op": "equals", "value": "" }
  },
  "responses": [
    {
      "status": 200,
      "headers": { "content-type": "application/json; charset=utf-8" },
      "body": "{\"data\":[]}",
      "delayMs": 0
    }
  ],
  "sequence": "hold",
  "scenarioIds": [],
  "createdAt": "2026-12-02T12:00:00.000Z",
  "updatedAt": "2026-12-02T12:00:00.000Z"
}
```

### `match`

| Field | Values | Notes |
| --- | --- | --- |
| `url` | string, required | Matched against the **full URL**, including query string. |
| `urlType` | `exact` \| `glob` \| `regex` \| `contains` | Default `glob`. |
| `method` | `GET` \| `POST` \| `PUT` \| `PATCH` \| `DELETE` \| `HEAD` \| `OPTIONS` \| `*` | Case-insensitive; `*` = any. |
| `graphql.operationName` | string | Exact match on JSON `operationName`. |
| `graphql.queryContains` | string | Substring of JSON `query`. |
| `body.path` | string | Dot/bracket path, e.g. `variables.id`, `items[0].sku`. `$` prefix allowed. |
| `body.op` | `equals` \| `contains` \| `regex` \| `exists` | Default `equals`. |
| `body.value` | string | Compared as a string; numbers/booleans are stringified. Ignored by `exists`. |

URL semantics:

| Type | `*/v1/users*` means |
| --- | --- |
| `exact` | the literal text `*/v1/users*` (do not use `*` here) |
| `glob` | `https://api.test/v1/users?page=1`, `https://api.test/v1/users` |
| `regex` | a JavaScript `RegExp` source, unanchored unless you anchor it |
| `contains` | any URL containing `*/v1/users*` |

Because `exact` includes the query string, prefer `glob` when a request has
volatile parameters. **Save as mock** writes `origin + pathname + "*"` as a glob,
which is usually what you want.

Body and GraphQL matching require a JSON request body. If the body is not JSON,
a path condition does not match; a raw `contains`/`regex` on an empty path still
works.

### `responses`

| Field | Range | Notes |
| --- | --- | --- |
| `status` | 100–599 | Synthetic response status. |
| `headers` | object of strings | Header names are lowercased on save. `content-type` is inferred if absent. |
| `body` | string, ≤ 256 KB | Sent exactly as written. JSON is not reformatted. |
| `delayMs` | 0–60000 | Added before the response; scenario latency is added on top. |

A rule needs at least one response; up to 20 are allowed.

### `sequence`

Only meaningful with two or more responses.

| Mode | Behaviour |
| --- | --- |
| `hold` | First, second, … then the last response repeats. |
| `cycle` | First, second, … then starts over. |
| `once` | Each response once; after the last, the rule stops matching and the request goes to the network (or the next rule). |

Cursors are per rule, per document. Reloading the page resets them.

### `scenarioIds`

If non-empty, the rule runs only while one of those scenarios is active. A rule
without scenario tags runs in every scenario, including Happy Path.

### Pro requirements

A rule needs Pro when any of these is true:

- more than one response (sequential),
- `graphql.operationName` or `graphql.queryContains` is set,
- `body.path` or `body.value` is set.

Without an active licence the rule is kept and shown, but **skipped** by the
engine. This prevents a half-executed sequence from surprising the page.

## Scenario

```json
{
  "id": "sc_custom",
  "name": "Payments are down",
  "description": "Use during the incident demo",
  "builtIn": false,
  "urlFilter": "*/api/payments/*",
  "ruleIds": [],
  "overrides": {
    "status": 503,
    "latencyMs": 500,
    "body": "",
    "headers": { "retry-after": "30" }
  },
  "createdAt": "2026-12-02T12:00:00.000Z",
  "updatedAt": "2026-12-02T12:00:00.000Z"
}
```

| Field | Notes |
| --- | --- |
| `urlFilter` | Glob applied to the full URL. `*` = everything. |
| `overrides.status` | `null` for no fault, or 100–599. |
| `overrides.latencyMs` | Added to every matching request, mocked or real. |
| `overrides.body` | Empty = a standard JSON error for the status. |
| `overrides.headers` | Merged over `content-type: application/json`. |
| `builtIn` | True for the four shipped scenarios; they can be edited but not deleted. |

Precedence: **scenario fault → first matching rule → network**. Faults and
scenarios are Pro; without a licence `activeScenarioId` is ignored by the page
engine.

The four built-ins:

| Id | Name | Effect |
| --- | --- | --- |
| `sc_happy` | Happy Path | No fault, no added latency |
| `sc_auth401` | Auth Expired 401 | 401 + `{"error":"unauthorized",…}` |
| `sc_outage500` | Server Outage 500 | 500 + `{"error":"internal_server_error",…}` |
| `sc_slow3g` | Slow 3G | +2000 ms |

## Minimal hand-written example

```json
{
  "format": "mockreplay.rules",
  "version": 1,
  "rules": [
    {
      "name": "Login fails once, then succeeds",
      "enabled": true,
      "match": { "url": "*/api/login", "urlType": "glob", "method": "POST" },
      "sequence": "once",
      "responses": [
        { "status": 500, "headers": { "content-type": "application/json" }, "body": "{\"error\":\"boom\"}" },
        { "status": 200, "headers": { "content-type": "application/json" }, "body": "{\"token\":\"t\"}", "delayMs": 300 }
      ]
    }
  ],
  "scenarios": []
}
```

Import it from **Rules → Import JSON**. The rule is Pro (sequence); if no licence
is active it will be stored with a “paused · Pro” badge and will not answer until
Pro is verified.

## Validation rules

- `name` required, ≤ 80 characters.
- `url` required, ≤ 2048 characters; `regex` must compile.
- `status` integer 100–599; `delayMs` ≤ 60,000; body ≤ 256 KB.
- `sequence` other than `hold` needs at least two responses.
- `scenario.urlFilter` required; `overrides.status` null or 100–599.
- On import, **any** invalid rule rejects the whole file, with a message naming
  the rule and field. Nothing is partially applied.
