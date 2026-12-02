# Privacy policy — MockReplay

Last updated: 2 December 2026

MockReplay is a Chrome extension that helps developers capture and mock the API
requests a web page makes. It is built to work without an account and without
sending your browsing data anywhere.

## What MockReplay stores

All of this stays in your browser, in `chrome.storage.local` or
`chrome.storage.session`:

- **Rules** you create or import: names, URL patterns, status codes, headers,
  response bodies, delays, sequence settings and scenario tags.
- **Scenarios**: names, URL filters, fault status/body and latency.
- **Settings**: whether interception and capture are on, how many requests to
  keep, the last panel tab you opened.
- **Licence record**: the Gumroad licence key, the time it was verified and the
  purchase email if Gumroad returns one. The key is kept locally and is never
  included in rule exports.
- **Request log**: for the active tab, method, URL, status, duration, request
  and response bodies (up to 30 KB each) and response headers. This is stored in
  `chrome.storage.session`, is capped (200 requests per tab by default) and is
  cleared when you press **Clear**, when you reset MockReplay, or when the tab
  closes.

Nothing in that list is uploaded, synced or shared. There is no analytics, no
crash reporting and no remote configuration.

## What leaves your browser

One request, and only when you press **Verify licence**:

`POST https://api.gumroad.com/v2/licenses/verify`

with the product id, your licence key and `increment_uses_count=false`. Gumroad's
answer (valid, refunded, purchase email) is stored locally so the licence keeps
working offline for 14 days. No browsing data, rules or request logs are part of
that request. Gumroad's own privacy policy applies to it.

If you never open Settings and never press Verify, MockReplay makes no network
requests of its own. The pages you visit continue to make their normal requests;
MockReplay only observes the `fetch` and `XMLHttpRequest` calls made in the tab
and, when you have a matching rule, answers them before they reach the network.

## What MockReplay can see

Because it must patch the page's networking functions, MockReplay's content
script runs on every `http(s)` page and can see the URLs, request bodies and
response bodies of `fetch`/`XMLHttpRequest` calls in that page. It uses them to:

- show the request list in the side panel,
- decide whether one of your rules matches,
- build a rule when you press **Save as mock**.

You choose which tabs to work in; the panel always shows the active tab's log.
Capturing can be turned off in Settings without turning off mocking.

## Sharing

MockReplay does not sell, rent or transfer user data. Data is shared only:

- with Gumroad, when you verify a licence (see above),
- if you export a rules file yourself and choose to share it,
- if required by law.

Chrome Web Store's Limited Use requirements are met: data is used only for the
extension's single purpose (API mocking and replay for developers), not for
advertising, and not to determine creditworthiness.

## Children

MockReplay is a developer tool and is not directed to children under 13.

## Changes

If this policy changes, the date above changes and the new version ships with
the extension update. Material changes will be noted in `CHANGELOG.md`.

## Contact

Minchang Hwang — hwmich0305@gmail.com

Source and issue tracker: https://github.com/Change03/mockreplay-api-mocker
