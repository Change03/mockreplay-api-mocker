# MockReplay — API mock & replay for Chrome

Capture the API calls a page really makes, answer them with your own rules, flip the whole app into an expired session or a server outage, then export the exact mocks as Playwright routes or MSW handlers.

No account. No proxy. No cloud. Everything lives in `chrome.storage.local`.

Already record flows with **RecSuite**? The exported Playwright file drops into the same `tests/` folder, so the flow and the network state ship together.

![MockReplay](screenshots/cws/slide-1-traffic-1280x800.png)

## Why another API mocker

Browser mockers are not rare. What is rare is getting a mock you proved in the browser into the test suite without retyping it:

| | Typical mocker | MockReplay |
| --- | --- | --- |
| Capture real fetch/XHR | yes | yes |
| Rules, status, headers, body, delay | yes | yes |
| Fail the whole app on purpose | per rule | one-click scenario: 401 / 500 / Slow 3G |
| Retry / polling tests | one response | sequential responses (hold, cycle, once) |
| GraphQL | URL only | `operationName` + query + request-body conditions |
| **From a live mock to committed code** | copy by hand | **Playwright `page.route()` and MSW handlers, one click** |
| Local first | varies | no account, nothing leaves the browser |

The free extension is deliberately generous: unlimited rules and JSON import/export. Pro ($29 Personal / $79 Team, one-time) adds scenarios, sequences, GraphQL/body matching and code export.

## Install

**Free — [Chrome Web Store](https://chromewebstore.google.com/detail/jmkelahlcbbmggmjjhkbfmlagpjkipkn).** [Install MockReplay](https://chromewebstore.google.com/detail/jmkelahlcbbmggmjjhkbfmlagpjkipkn), pin it, open any page and click the toolbar icon; the side panel opens. Reload the page once — content scripts only run on new documents.

**Pro — [Gumroad](https://hwmich5.gumroad.com/l/mockreplay).** The one-time licence ($29 Personal / $79 Team) comes with the full source ZIP: extension, tests, docs, demo server and build scripts. Unzip it, then:

1. Open `chrome://extensions` and turn on **Developer mode**.
2. **Load unpacked** and select `mockreplay/extension/`.
3. Pin MockReplay, open **Settings → Licence** and paste the key from your Gumroad receipt.

Chrome 116 or newer is required (`world: "MAIN"` content scripts, side panel API).

## Quick start

**See what a page calls.** Use the page normally. Every `fetch` and `XMLHttpRequest` appears under **Traffic** with method, URL, status, duration and response body.

**Turn one call into a mock.** Click a request → **Save as mock**. MockReplay fills a rule with the real status, headers and body. Edit the body, set a delay, save. Reload the page: the request is now answered locally and marked `mock` in the list.

**Change the whole app's mood.** Open **Scenarios** (Pro) and activate **Auth Expired 401** — every fetch/XHR that matches the scenario filter gets 401 with a standard JSON error, including requests that have their own rules. **Server Outage 500** and **Slow 3G** work the same way. **Happy Path** removes the injected fault.

**Ship it as a test.** Open **Export**, choose Playwright or MSW, TypeScript or JavaScript, and copy or download the file. The generated code carries the same matching, order, sequence and latency. It imports nothing from MockReplay.

## Features

### Free

- Live capture of `fetch` and `XMLHttpRequest` in the active tab: URL, method, status, duration, response preview, request body, response headers.
- Unlimited rules, **Save as mock** from any captured request.
- URL matching: `exact`, `glob` (`*`), `regex`, `contains`, plus HTTP method.
- Custom status, response headers, response body and per-response latency.
- Per-rule ON/OFF, duplicate, reorder (first match wins).
- JSON import/export of all rules; nothing is uploaded.
- Per-tab request log, capped and stored in `chrome.storage.session`.

### Pro

- **Scenario presets**: Happy Path, Auth Expired 401, Server Outage 500, Slow 3G, plus your own scenarios with a URL filter, fault status, fault body and latency.
- **Sequential responses**: 500 then 200 for retries, 202 then 200 for polling. Modes: `hold`, `cycle`, `once`.
- **GraphQL matching**: `operationName`, query substring, and JSON request-body conditions (`variables.id equals 42`).
- **Code export**: Playwright `page.route()` or MSW `http.*` handlers, TypeScript or JavaScript, with sequence counters and scenario faults reproduced.
- Licence via Gumroad, verified once and cached for 14 days offline.

Pro rules created before a licence is active are kept but **paused**, so an unlicensed browser never answers with a partial sequence.

## Rule matching reference

Rules are evaluated top to bottom; the first enabled match wins.

```json
{
  "name": "Users list returns 200",
  "enabled": true,
  "match": {
    "url": "*/v1/users*",
    "urlType": "glob",
    "method": "GET",
    "graphql": { "operationName": "GetUser", "queryContains": "" },
    "body": { "path": "variables.id", "op": "equals", "value": "42" }
  },
  "responses": [
    { "status": 200, "headers": { "content-type": "application/json" }, "body": "{\"data\":[]}", "delayMs": 0 },
    { "status": 500, "headers": { "content-type": "application/json" }, "body": "{\"error\":\"boom\"}", "delayMs": 250 }
  ],
  "sequence": "cycle",
  "scenarioIds": []
}
```

- `url` is matched against the **full URL** (`https://api.example.com/v1/users?page=2`).
- `exact` compares the whole URL. `contains` is a substring. `glob` turns `*` into “anything”. `regex` is a JavaScript `RegExp`.
- `method` is `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS` or `*`.
- `graphql.operationName` matches the JSON `operationName`; `queryContains` matches a substring of `query`.
- `body.path` is a dot/bracket path into the JSON body. With an empty path the raw body is matched. `op` is `equals`, `contains`, `regex` or `exists`.
- `sequence` only matters with more than one response: `hold` repeats the last, `cycle` starts over, `once` stops matching and lets the request reach the network.
- A rule with `scenarioIds` runs only while one of those scenarios is active.

Precedence: **active scenario fault → first matching rule → real network**. Scenario latency is added to whichever wins; for real requests, MockReplay waits before handing the response back.

## Permissions

| Permission | Why |
| --- | --- |
| `storage` | Rules, settings and the per-tab request log. |
| `sidePanel` | The whole UI lives in Chrome's side panel. |
| `https://api.gumroad.com/*` | Only when you press **Verify licence**. The key is posted to Gumroad's public licence endpoint. |
| Content scripts on `http(s)://*` | To patch `fetch`/`XMLHttpRequest` at `document_start` on pages you choose to use. |

There is no analytics, no remote config, no account and no third-party script.

## Known limits

- Only `fetch` and `XMLHttpRequest` are intercepted. `EventSource`, WebSockets, `sendBeacon` and browser-internal requests are not.
- Rules are visible to the page (they have to be, to answer its requests). Do not put real secrets in a mock body.
- A page that captures `window.fetch` before `document_start` cannot be fixed by any extension. Reload after install.
- `chrome://`, the Chrome Web Store and other extension pages do not run content scripts.
- Synthetic responses have no CORS preflight; they are handed to the page directly.
- 204/205/304 responses are sent without a body, as the Fetch spec requires.
- For a mocked XHR, `progress` events and `xhr.timeout` are not simulated; `readystatechange`, `load`, `loadend` and `abort` are.

## Repository

This is the public showcase: what the extension does, how it is put together, its privacy policy and the store artwork. It does not contain the extension source or the build output. The complete source (MIT) ships inside the Gumroad product ZIP, so a buyer can read, test and modify everything they run.

## Development (in the product ZIP)

```bash
npm test          # 166 unit, integration and simulation tests (Node 20+)
npm run build     # dist/mockreplay-cws-v1.0.0.zip + dist/mockreplay-v1.0.0.zip
npm run verify    # ZIP integrity, manifest, icons, screenshots
python3 scripts/make-icons.py     # needs Pillow
python3 scripts/make-images.py    # needs Pillow + numpy
node demo/server.mjs   # http://localhost:4173 — a small API to practise on
```

The extension has no build step: every file is a classic script attached to `globalThis.MockReplay`, which is also what the tests load. That keeps the shipped artifact and the tested artifact identical.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and [`docs/RULES.md`](docs/RULES.md).

## Licence

MIT. See [LICENSE](LICENSE).
