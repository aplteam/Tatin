# GitHub throttling and the README fetcher

Written on 2026-12-12, for version 0.130.0.

## How the server fetches a README

The server fetches READMEs from `raw.githubusercontent.com` without authentication. `GetReadmeUrls` builds the list of URLs for one package: four spellings of the file name (`README.md`, `README.MD`, `ReadMe.md`, `readme.md`), each tried against the two spellings of the tag (`v1.2.3` and `1.2.3`). That makes 8 URLs, followed by the same four spellings on `HEAD`, the default branch, when the repository is named after the package. `FetchReadme` works through the list until one URL returns the file.

A package whose repository carries the tag usually costs one request. A package without the tag costs 9 to 12 requests: 8 to learn that the tag is not there, then up to 4 on the default branch. Every request opens a new connection. `ProcessReadmes` waits one second between packages.

## When throttling may happen

Since May 2025 GitHub has applied tighter limits to unauthenticated requests, and downloads from `raw.githubusercontent.com` are named among them. GitHub publishes no figures for that host, and its responses carry no rate-limit headers (checked with `curl` on 2026-12-12: only Varnish cache headers), so the server cannot know how close it is to the limit.

Normal traffic is small: a published package costs a few requests, plus up to two retries if its tag is missing. The risky case is a walk over many packages at once. The maintenance job `ResetUntaggedReadmes.aplf` produces exactly that. With 1,000 major version lines, half of them without a tag, it makes 500 packages due at once. Each costs 9 to 12 requests, so the walk sends about 6,000 requests in roughly half an hour. It happens three times: on the first walk, a day later and a week later. Whether that triggers throttling is unknown, and finding out would mean provoking it.

## What throttling did before version 0.130.0

`FetchReadme` treated every HTTP response as an answer from GitHub. A response other than 200 moved it on to the next URL, and when no URL returned the file the result was `'none'`, meaning "this repository has no README". So a throttled package was recorded as having none. A `'none'` was tried again on the same schedule as a failure, a day and a week later, but a package throttled on all three attempts kept that wrong answer for good.

The new retries in 0.130.0 made this worse. Before, a README once fetched was final, branch or tag. Now a README from the default branch is fetched again while the server waits for the tag, and `StoreReadme` deletes the stored Markdown on `'none'`. Without the change below, a throttled retry would have removed a README that the page was showing at the time.

The walk also carried on after a throttled package. Every package left in that walk would have been throttled too, so one throttling episode could have used up an attempt for hundreds of packages within minutes.

## What the server does now

- `FetchReadme` returns the status `'throttled'` at the first such answer. raw.githubusercontent.com does not use 403 for anything else: a private repository and one that does not exist both return 404 (checked with `curl` on 2026-12-12).
- For a 5xx, `FetchReadme` returns `'error'`. That counts as one of the three attempts, and the package comes round again later. A stored README stays in place.
- `FetchAndStoreReadme` does not record a throttled attempt, so the package keeps all its attempts.
- `ProcessReadmes` stops at the first throttled package, writes one line to the application log and does not record the walk as complete. The next housekeeping run starts a new walk. Packages already fetched are no longer due, so in effect it carries on where it stopped. `BackfillReadmes` stops the same way, and the throttled package is the last row of its result.

Tests `Test_Readme_040` to `Test_Readme_042` cover `FetchReadme`, `FetchAndStoreReadme` and `BackfillReadmes`, using a stand-in for Rumba. `ProcessReadmes` has no test of its own because it needs the server's globals.

## What risk is left

Throttling can still happen, and nothing in the server makes it less likely. A throttled request no longer loses a README or an attempt, though; it only delays the walk.

While GitHub keeps throttling, every housekeeping run starts a walk that stops at its first request. With the default `HouseKeepingInterval` of 30 seconds, that is one request and one log line every 30 seconds. A backoff, such as recording the time of the throttle and waiting an hour before the next walk, would avoid both. It was left out on purpose until the log shows that throttling actually happens.

## Would authenticating the server help?

To a point. A token raises the limit but does not remove it, and it probably helps only if the server also changes where it fetches from.

### A token on the current URLs probably changes nothing

GitHub says that authenticated users keep higher limits, but gives no figures for raw.githubusercontent.com. Reports in GitHub's community forum say that this host does not honour a token in the way the REST API does, and some users see 429s with a token anyway. None of this is official. Still, sending a token with the current requests may well make no difference.

### The REST API is the documented route

GitHub documents authenticated requests for the REST API at api.github.com. Its limit without a token is 60 requests an hour; with one, the commonly quoted figure is 5,000 an hour, which has not been checked against GitHub's documentation.

The endpoint that matters is `GET /repos/{owner}/{repo}/readme`, which returns the repository's README whatever its file name is spelled. It was tried without a token on 2026-12-12:

| Request | Answer |
|---|---|
| `/repos/aplteam/Tatin/readme` | 200, the README of the default branch |
| `/repos/aplteam/Tatin/readme?ref=v0.127.0` | 200, the README of that tag |
| `/repos/aplteam/Tatin/readme?ref=v999.0.0` | 404, with the message `No commit found for the ref v999.0.0` |
| `/repos/python/cpython/readme` | 200, `README.rst` |

Every answer carried `X-RateLimit-Limit: 60`, `X-RateLimit-Remaining`, `X-RateLimit-Used`, `X-RateLimit-Resource: core` and `X-RateLimit-Reset`, the time the limit resets in seconds since 1970. Unlike raw.githubusercontent.com, the REST API tells the server how much of its limit is left and when it starts afresh, so the server could wait exactly that long instead of trying again at every housekeeping run.

One request per ref replaces the four spellings of the file name. The server would ask for `?ref=v1.2.3`, then `?ref=1.2.3`, and then without a ref for the default branch, so a package without a tag would cost at most 3 requests instead of 12. Without `?ref=` the endpoint always answers with the default branch.

The header `Accept: application/vnd.github.raw+json` makes the answer the README itself. That is the wrong choice for Tatin, because the file name is then lost:

- The server records a `github.com/.../blob/...` URL for the source link on the package page. Without the file name it cannot build that URL.
- The endpoint returns whatever README GitHub prefers, and that is not always Markdown: for `python/cpython` it is `README.rst`. The server must check the name and treat anything but `.md` as no README, as it does now by asking only for `.md` files.

The default JSON answer has everything in the same single request: `name`, `path`, `html_url` (the blob URL, with the ref resolved, so `main` rather than `HEAD`), `download_url`, and `content` with `encoding` set to `base64`. Tatin can decode that already: `Registry.Base64` exists, and so does `APLTreeUtils2.Base64`. The decoded bytes then go through `Utf8ToText` as now.

With a token and the `/readme` endpoint, the reset walk above would cost between 1,000 and 1,500 requests, well below 5,000 an hour. For a registry of this size, throttling would then stop being a practical concern.

### Why the raw URLs must stay

Without a token, the REST API allows only 60 requests an hour, which a single reset walk would use up within its first minutes. A server without a token, such as any private Tatin server whose owner never set one up, would be worse off on the REST API. So the raw URLs would stay as the path used when no token is configured, and the REST API would be a second path next to them.

### What it would cost

- A token to manage: an INI entry, which must stay out of the INI template because the token is a secret, and renewal whenever a fine-grained token expires. A fine-grained personal access token with read-only access to public repositories should be enough. An expired or revoked token shows up as a 401. That says nothing about the package, so like throttling it must not count as an attempt, and it has to go into the log, where the server's owner sees it.
- A second fetch path with its own tests, next to the raw one.
- A documentation section on creating a token with the least permissions needed (read-only access to public repositories).

It is a feature of its own. The current plan is to leave it for a later release, and to wait until the log shows that throttling actually happens.

## Sources

- [Updated rate limits for unauthenticated requests](https://github.blog/changelog/2025-05-08-updated-rate-limits-for-unauthenticated-requests/) (GitHub changelog, 2025-05-08)
- [Rate limits for the REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api) (GitHub Docs)
- [Error 429 when accessing repository files without login](https://github.com/orgs/community/discussions/159123) (community discussion #159123)
- [HTTP 429 errors on authenticated requests to *.githubusercontent.com](https://github.com/orgs/community/discussions/159645) (community discussion #159645)
