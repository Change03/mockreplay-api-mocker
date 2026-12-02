# Architecture

```
┌───────────────────────────── page (MAIN world) ─────────────────────────────┐
│ fetch / XMLHttpRequest                                                      │
│   0. lib/interceptor.js patches window.fetch and window.XMLHttpRequest      │
│   1. match.js resolves the request against the page state (rules/scenario)  │
│   2. matching request → synthetic Response / XHR events (no socket)         │
│   3. everything else → real network, then response body copied             │
│   4. captures and hits → window.postMessage({source:'mockreplay-page'})     │
└───────────────────────────────────┬─────────────────────────────────────────┘
                                    │ window.postMessage (same document)
┌────────────────────────── content/bridge.js (ISOLATED) ────────────────────┐
│  - chrome.runtime.sendMessage({type:'MR_PAGE_EVENT'})                      │
│  - chrome.storage.local fast path → page state                             │
│  - chrome.runtime.onMessage MR_STATE_PUSH → page                           │
└───────────────────────────────────┬─────────────────────────────────────────┘
                                    │ extension messaging
┌──────────────────────────── background.js (service worker) ────────────────┐
│  - source of truth: chrome.storage.local['mr.state.v1']                    │
│  - request log: chrome.storage.session['mr.traffic.<tabId>']               │
│  - hit counters: chrome.storage.session['mr.hits']                         │
│  - licence verify: POST api.gumroad.com (user action only)                 │
│  - broadcasts MR_STATE_PUSH to every tab after a mutation                  │
└───────────────────────────────────┬─────────────────────────────────────────┘
                                    │ chrome.runtime messages
┌──────────────────────────── ui/panel.html + panel.js ──────────────────────┐
│  - side panel, five views: Traffic, Rules, Scenarios, Export, Settings     │
│  - renders captured traffic, edits rules/scenarios, generates code         │
│  - downloads files with a Blob URL (no downloads permission)               │
└────────────────────────────────────────────────────────────────────────────┘
```

## Why these pieces

**MAIN world, not `chrome.webRequest`.** `webRequest` can observe headers but
cannot return a body to the page in MV3 without `debugger`. Patching `fetch` and
`XMLHttpRequest` at `document_start` keeps the extension permission-light (no
`debugger`, no `webRequest`, no proxy) and produces real `Response` objects the
page can consume. The cost is that only page JavaScript traffic is visible; that
is stated in the README.

**Classic scripts, no build step.** `lib/*.js` files attach one namespace,
`globalThis.MockReplay`, and have no imports. The same bytes run in the page, in
the service worker (`importScripts`) and in the panel, and the tests load them
into a Node VM. A bundler would add a build artifact that the tests could not
guarantee is what ships.

**Isolated-world bridge.** The MAIN world has no `chrome.*`. `content/bridge.js`
is the only channel. It also reads `chrome.storage.local` directly so the first
fetch on a page is covered without waiting for a service-worker cold start.

**Service-worker suspension.** The worker can be killed at any time. Mutable
state is persisted before the response is sent (`persist()` awaits
`chrome.storage.local.set`), the request log lives in `chrome.storage.session`
(not memory), and page state can be rebuilt from storage alone. Traffic writes
are serialised through a promise queue so bursts cannot lose entries.

**Sequence state lives in the page.** Sequential responses must be decided
synchronously and per document. `lib/match.js` keeps cursors in a `Map` keyed by
rule id inside the interceptor; a reload resets them, which is what a tester
expects. The panel shows the index of the last hit, not a durable counter.

## Message protocol

Page → bridge (`window.postMessage`):

| Type | Payload | Meaning |
| --- | --- | --- |
| `MR_READY` | — | MAIN world installed; ask for state |
| `MR_CAPTURE` | `entry` | a request finished (mocked or real) |
| `MR_HIT` | `hit` | a rule/scenario answered a request |

Bridge → worker (`chrome.runtime.sendMessage`):

| Type | Payload | Meaning |
| --- | --- | --- |
| `MR_GET_PAGE_STATE` | — | build the reduced state for this page |
| `MR_PAGE_EVENT` | `event` | forward capture/hit with `sender.tab.id` |

Panel → worker:

| Type | Payload | Returns |
| --- | --- | --- |
| `MR_GET_BOOTSTRAP` | — | full state, licence summary, product configured |
| `MR_GET_TRAFFIC` / `MR_CLEAR_TRAFFIC` | `tabId` | entries + hit counts |
| `MR_UPSERT_RULE` / `MR_DELETE_RULE` / `MR_TOGGLE_RULE` | rule, id | new state |
| `MR_DUPLICATE_RULE` / `MR_MOVE_RULE` / `MR_REORDER_RULES` | id, direction, ids | new state |
| `MR_ACTIVATE_SCENARIO` / `MR_UPSERT_SCENARIO` / `MR_DELETE_SCENARIO` | id/scenario | new state, `code:'pro-required'` |
| `MR_SET_SETTINGS` | patch | new state |
| `MR_IMPORT` | json, mode | new state, errors/warnings |
| `MR_VERIFY_LICENSE` / `MR_CLEAR_LICENSE` | key | new state, licence summary |
| `MR_RESET_STATE` | — | default state |
| `MR_OPEN_BUY` / `MR_OPEN_PRIVACY` / `MR_RELOAD_TAB` | — | opens a tab / reloads |

Worker → panel (`chrome.runtime.sendMessage`): `MR_TRAFFIC_APPEND`, `MR_HIT`,
`MR_SETTINGS_CHANGED`, `MR_TRAFFIC_CLEARED`.

Worker → bridge → page: `MR_STATE_PUSH` / `MR_STATE`.

## Storage

| Key | Area | Contents | Cap |
| --- | --- | --- | --- |
| `mr.state.v1` | local | rules, scenarios, settings, licence record | rules unlimited, 20 responses/rule, 256 KB/body |
| `mr.traffic.<tabId>` | session | request entries | 20–1000 per tab (default 200) |
| `mr.hits` | session | per-rule count/last hit | 300 rules |

The state is versioned (`version: 1`). `schema.normalizeState` rejects files
from a newer version and repairs what it can from older ones. Built-in scenarios
are re-created on every load, so a user cannot delete them by accident.

## Matching and precedence

1. If a scenario is active **and Pro is active**, and the request URL matches the
   scenario's glob filter, return the scenario fault (401/500/…) with its body,
   headers and latency.
2. Otherwise walk rules in order (priority desc, then array order). Skip
   disabled rules, rules whose `scenarioIds` do not include the active scenario,
   and Pro rules without a licence. The first URL + method + GraphQL + body match
   wins.
3. Otherwise let the real request through.

Scenario latency is added to a mocked response's own delay, and to real
responses (the interceptor waits before returning them). This mirrors what the
generated Playwright/MSW code does.

## Security properties

- No `eval`, no `new Function`, no inline scripts, no remote code. All scripts
  are extension files loaded by the manifest or panel HTML.
- The page receives only rules, scenarios, `licensed`, `activeScenarioId` and
  three capture settings. The licence key never leaves the worker.
- The only host permission is `https://api.gumroad.com/*`, used by one `fetch`
  in `MR_VERIFY_LICENSE`.
- The panel escapes every URL, header, body and name before inserting it into
  HTML.
- `interceptor-main.js` deletes `window.MockReplay` after installation to reduce
  the surface the page can poke; the page can still observe the rules in posted
  messages, which is documented.

## Tests

`tests/` loads the real scripts into `node:vm` contexts with fake `fetch`,
`XMLHttpRequest`, timers and DOM events. No jsdom and no Playwright browser are
required, so `npm test` runs anywhere Node 20 runs. Generated code is checked
with `node --check` (JavaScript) and structural assertions (TypeScript); the
`verify-dist` script checks the ZIPs with Python's `zipfile`.

## File map

```
extension/
  manifest.json            MV3, two content scripts, one optional command
  background.js            worker: state, traffic, licence, messages
  lib/util.js              strings, bytes, headers, URLs
  lib/schema.js            rule/scenario schema, validation, import/export
  lib/state-ops.js         pure mutations used by the worker
  lib/match.js             matching engine, sequences, scenarios
  lib/interceptor.js       fetch/XHR patching, synthetic responses
  lib/generators.js        Playwright + MSW code generation
  lib/license.js           Gumroad verify + offline grace
  lib/page-state.js        reduced state for pages, traffic sanitising
  lib/config.js            product id (placeholder), URL, support email
  content/interceptor-main.js  MAIN-world bootstrap
  content/bridge.js            isolated-world bridge
  ui/panel.html|css|js     side panel
scripts/                   icons, marketing images, packaging, verification
tests/                     unit, integration, simulation
demo/                      local API server + page to practise on
```
