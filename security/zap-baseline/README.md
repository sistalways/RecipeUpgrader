# DAST: OWASP ZAP Baseline Scan

**Date:** December 29, 2026
**Tool:** OWASP ZAP baseline scan (`ghcr.io/zaproxy/zaproxy:stable`, `zap-baseline.py`), run in Docker
**Targets (both mine):**
- Frontend (Cloudflare Pages): `https://recipeupgrader.pages.dev`
- API (Render): `https://recipeupgrader-api.onrender.com`

**Result:** 0 failures on either host. 2 real findings fixed and verified with curl and a rescan. Every other alert was triaged with evidence.

| Host | Before | After |
|---|---|---|
| Frontend | 0 FAIL, 7 WARN, 61 PASS | 0 FAIL, 5 WARN, 63 PASS |
| API | 0 FAIL, 2 WARN, 66 PASS | 0 FAIL, 2 WARN, 66 PASS (warnings now informational) |

## Why a baseline scan

The baseline scan is passive. It crawls the site for a minute or two and checks the responses, but it never sends attack payloads. That made it safe to run against the live deployment. It complements the static checks already in CI (CodeQL and Dependabot), which read the code but never see the headers the hosting platforms actually send.

## Method

1. Woke the API (Render's free tier sleeps) with `GET /api/health`.
2. Ran the baseline scan against each host:
   ```bash
   docker run --rm -v "$(pwd)":/zap/wrk/:rw -t ghcr.io/zaproxy/zaproxy:stable \
     zap-baseline.py -t https://recipeupgrader.pages.dev \
     -r frontend-report.html -J frontend-report.json -m 2

   docker run --rm -v "$(pwd)":/zap/wrk/:rw -t ghcr.io/zaproxy/zaproxy:stable \
     zap-baseline.py -t https://recipeupgrader-api.onrender.com/api/health \
     -r api-report.html -J api-report.json -m 1
   ```
3. Didn't trust the report on its own. For every alert, pulled the real response headers with `curl -sI` and compared them against `apps/web/public/_headers` and the API's Helmet setup in `apps/api/src/server.ts`.
4. Fixed the real findings, confirmed each fix with curl after deploy, then rescanned.

Note: the docker command exits with a nonzero code whenever ZAP reports warnings, so Docker shows a "container error" message. Nothing actually failed.

## Findings

### Fixed

| # | Host | Alert | Evidence | Fix |
|---|---|---|---|---|
| 1 | Frontend | Strict-Transport-Security Header Not Set (10035) | No `strict-transport-security` in the curl output | Added `Strict-Transport-Security: max-age=31536000; includeSubDomains` to `_headers`. Left out `preload`, since `pages.dev` is Cloudflare's domain, not mine. |
| 2 | Frontend | Permissions Policy Header Not Set (10063) | No `permissions-policy` in the curl output | Added `Permissions-Policy: camera=(), microphone=(), payment=(), usb=(), geolocation=(self)`. Geolocation stays allowed for the site itself because `RecipeForm.tsx` uses it for the nearby-stores feature. |
| 3 | API | Storable and Cacheable Content (10049) | No `cache-control` header on any API response; confirmed in the code (nothing set one) | Added a Fastify `onSend` hook that sets `Cache-Control: no-store` on every response. ZAP only reached public routes, but the same gap applied to `/api/recipes`, which returns a user's saved recipes, so the fix covers it too. After the fix, ZAP reports this rule as "Non-Storable Content." |

### Accepted risk

| Host | Alert | Why it's accepted |
|---|---|---|
| Frontend | Cross-Domain Misconfiguration (10098) | Cloudflare Pages adds `access-control-allow-origin: *` to static files. They're public files with no cookies or credentials, so a cross-origin read exposes nothing that isn't already public. I'd revisit this if the frontend ever served private data. |
| Frontend | Cross-Origin-Embedder-Policy Missing (90004) | COEP is only needed for cross-origin isolation features (such as SharedArrayBuffer), which the app doesn't use. Setting `require-corp` could block resources from loading. I'd revisit this if the app ever needs those features. |

### Informational

| Host | Alert | Explanation |
|---|---|---|
| Frontend | Re-examine Cache-control Directives (10015) and Storable but Non-Cacheable (10049) | `index.html` is served with `cache-control: public, max-age=0, must-revalidate`, so browsers check for a new version on every load. No private data is served from these pages. |
| Frontend | Modern Web Application (10109) | The frontend is a React single-page app, so ZAP's basic spider can't fully crawl it. |
| Frontend | `robots.txt` and `sitemap.xml` returning 200 | Neither file exists. Cloudflare's single-page-app fallback serves `index.html` instead. Confirmed with curl: both return `content-type: text/html` with the same `etag` as the homepage. No security impact. |
| API | Re-examine Cache-control Directives (10015) | After the fix, the API sends `Cache-Control: no-store`. This rule looks for `no-cache` and `must-revalidate` as well, but `no-store` is the strongest directive and already prevents any caching. |
| API | Spider error on `/` (404) | The API has no route at `/`, so a 404 is correct. |

## What the scan confirmed was already working

- **Frontend:** a strict Content Security Policy (no `unsafe-inline`), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `Referrer-Policy: no-referrer`, all from `_headers`. No vulnerable JavaScript libraries and no information leaks.
- **API:** Helmet's headers (HSTS, CSP, cross-origin opener and resource policies, nosniff, framing protection). Rate limiting is live in production: responses carry `x-ratelimit-limit: 100`, matching the 100 requests per 10 minutes in the code.

## Limits of this scan

- **Passive only.** A baseline scan doesn't send attacks, so it can't find injection or logic flaws. The input validation and prompt-injection defenses are covered by the automated tests described in [SECURITY.md](../../SECURITY.md).
- **Unauthenticated.** ZAP couldn't log in, so it never reached `/api/recipes` or `/api/upgrade`. Authorization on those routes was verified separately with a second test account (see SECURITY.md).
- **Limited crawl of the single-page app.** ZAP's AJAX spider would crawl the React frontend more deeply in a future scan.

## Lessons

- **Scanners report patterns, not proof.** Two of the frontend alerts (the robots.txt and sitemap.xml results) came from the same `index.html` being served for missing files. Checking the etag showed that in seconds.
- **The code isn't the whole picture.** CodeQL and Dependabot never flagged the missing HSTS or cache headers, because those depend on what the hosting platforms send. Only a scan of the live site showed them.
- **A fix isn't done until it's verified.** Each fix was confirmed with curl after deploy and again with a rescan.

## Evidence

Raw terminal output from each step is in [evidence/](evidence/). The key lines are below.

**Frontend, before the fix** ([full scan](evidence/02-frontend-scan-before.txt), [curl](evidence/03-frontend-curl-before.txt)). The scan flagged HSTS and Permissions-Policy, and curl confirmed neither header was sent:
```
WARN-NEW: Strict-Transport-Security Header Not Set [10035] x 5
WARN-NEW: Permissions Policy Header Not Set [10063] x 4
FAIL-NEW: 0     FAIL-INPROG: 0  WARN-NEW: 7     WARN-INPROG: 0  INFO: 0 IGNORE: 0       PASS: 61
```

**robots.txt is the homepage** ([curl](evidence/04-robots-spa-fallback.txt)). It returns `text/html` with the same etag as `/`:
```
$ curl -sI https://recipeupgrader.pages.dev            ->  etag: "de13282388fb01c100077b81957d2803"
$ curl -sI https://recipeupgrader.pages.dev/robots.txt ->  content-type: text/html; charset=utf-8
                                                           etag: "de13282388fb01c100077b81957d2803"
```

**Frontend, after the fix** ([curl](evidence/05-frontend-curl-after.txt), [full rescan](evidence/06-frontend-scan-after.txt)). Both headers are live, and both rules now pass:
```
strict-transport-security: max-age=31536000; includeSubDomains
permissions-policy: camera=(), microphone=(), payment=(), usb=(), geolocation=(self)

PASS: Strict-Transport-Security Header [10035]
PASS: Permissions Policy Header Not Set [10063]
FAIL-NEW: 0     FAIL-INPROG: 0  WARN-NEW: 5     WARN-INPROG: 0  INFO: 0 IGNORE: 0       PASS: 63
```

**API, before the fix** ([health check](evidence/01-api-health.txt), [full scan](evidence/07-api-scan-before.txt)):
```
WARN-NEW: Re-examine Cache-control Directives [10015] x 1
WARN-NEW: Storable and Cacheable Content [10049] x 5
FAIL-NEW: 0     FAIL-INPROG: 0  WARN-NEW: 2     WARN-INPROG: 0  INFO: 0 IGNORE: 0       PASS: 66
```

**API, after the fix** ([curl](evidence/08-api-curl-after.txt), [full rescan](evidence/09-api-scan-after.txt)). `no-store` is live, and rule 10049 changed from "Storable and Cacheable" to "Non-Storable." The curl output also shows rate limiting working in production:
```
cache-control: no-store
x-ratelimit-limit: 100
x-ratelimit-remaining: 99

WARN-NEW: Non-Storable Content [10049] x 5
FAIL-NEW: 0     FAIL-INPROG: 0  WARN-NEW: 2     WARN-INPROG: 0  INFO: 0 IGNORE: 0       PASS: 66
```

Full ZAP HTML reports are in [reports/](reports/).
