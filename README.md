# soos SEO Assistant

soos is a local-first React + Node SEO audit tool for sitemap, robots.txt, indexability, international SEO, lightweight performance checks, and Google Search Console diagnostics.

Runtime requirement: Node.js `^20.19.0` or `>=22.12.0`.

Detailed architecture, implementation status and the active roadmap are maintained in [DEVELOPMENT.md](DEVELOPMENT.md).
The June 2026 product-scope audit is maintained in [docs/product-audit-2026-06.md](docs/product-audit-2026-06.md).

The roadmap is organized by release:

- `v0.3`: modularization, automated tests, consistent errors, observability, and three-language QA.
- `v0.4`: internal crawl discovery, link graphs, URL normalization, and stronger indexability evidence.
- `v0.5`: deeper Search Console analysis and prioritized URL Inspection.
- `v0.6`: report navigation, filtering, history, and regression explanations.
- `v1.0`: security, privacy, migrations, accessibility, and operational readiness.

Paid scheduled scans such as Vercel Cron are intentionally excluded.

Production release, migration, recovery, rollback, and key-rotation procedures are maintained in [OPERATIONS.md](OPERATIONS.md).
Stored data, retention periods, Google disconnection, and complete current-session deletion are documented in [PRIVACY.md](PRIVACY.md).

## Features

- Accepts a website URL, sitemap URL, or robots.txt URL and detects the best audit target.
- Reads Sitemap files and sitemap indexes, including multiple entry points declared in `robots.txt` and their child sitemaps.
- Optional recursive same-site discovery to depth 2 with separate URL budgets and resumable background checkpoints.
- Internal link graph diagnostics for inbound/outbound links, homepage shortest paths, unreachable sitemap pages, weak linkage, and deep click paths.
- Recursive discovery, link graphs, URL-set differences, structured-data diagnostics, Googlebot log findings, URL Inspection results, alignment matrices, crawl-freshness rows, and per-reason coverage groups paginate without truncating analysis or exports.
- Report controls expose accessible names, live pagination/result counts, expandable-region relationships, and keyboard-scrollable URL alignment tables.
- Audits canonical, hreflang/alternate, title, description, H1, lang, viewport, JSON-LD, robots rules, and sitemap consistency.
- Preserves canonical declarations from both HTML and HTTP `Link` headers and reports invalid, duplicate, or conflicting signals.
- Detects duplicate hreflang languages, reused alternate targets, missing self-references, missing return links, and alternate canonical conflicts.
- Traces redirects hop by hop and detects loops, long chains, invalid destinations, hostname changes, and HTTPS downgrades.
- Optional raw-HTML page content checks and lightweight performance checks.
- On-demand PageSpeed Insights and optional dedicated Chrome UX Report tests with Core Web Vitals verdicts, SEO failures, performance diagnostics, redirects, warnings, and optimization opportunities, using a user-supplied Google API key held only in browser session storage.
- Meta robots, Googlebot meta, and `X-Robots-Tag` noindex diagnostics.
- Pause, resume, stop, background worker scans, history, CSV export, and summary export.
- Neon-backed background jobs, completed reports, and URL-batch checkpoints with automatic recovery after page refresh.
- Versioned Neon constraints validate migration names, JSON object storage, exact audit-job keys, 32-character session ownership, checkpoint batch shapes, lease IDs/tokens, and optimized session/status indexes.
- Request-driven serverless workers with Neon leases, so scan work completes inside each API request instead of relying on background promises.
- Google Search Console CSV import with English and Chinese column support.
- Google Search Console API integration for Search Analytics dimensions and URL Inspection.
- Search Analytics opportunities scale evidence thresholds to the selected date range, suppress low-sample period regressions, and confirm low CTR against conservative position bands with a 90% Wilson upper bound.
- Prioritized URL Inspection batches across sitemap technical anomalies, GSC pages outside sitemap, and internally discovered URLs outside sitemap.
- Search Console Sitemaps API status for submitted files, last download time, pending state, errors, warnings, and current-audit sitemap matching.
- A state-aware Google workspace: CSV import is offered only as a disconnected fallback; connected accounts get a compact property selector, automatic property-scoped sitemap status, Search Analytics, and URL Inspection without redundant connection-test controls.
- URL set comparison across sitemap, scanned internal links, Search Analytics, and Google sitemap/referrer signals.
- Sitemap orphan detection and HTTP/HTTPS, www, trailing-slash, and query URL variant diagnosis.
- Configurable URL comparison rules for preserving queries, removing tracking parameters, ignoring queries, and normalizing trailing slashes without rewriting crawl requests.
- URL variant classification for path case, default documents, protocol/hostname differences, query order, tracking, pagination, functional, and unknown parameters.
- JSON-LD graph parsing, common Google field rules, page-signal consistency checks, and rich results issue comparison.
- Local access-log analysis with verified Googlebot IPs and sitemap crawl comparison.
- Neon retained-task management and URL-level regression comparisons across repeated scans.
- OAuth refresh token support so access tokens can refresh automatically.
- Google OAuth uses the read-only Search Console scope. soos does not submit or delete sitemaps with the current connection.
- Shared frontend API client with structured request errors and a three-language React render fallback.
- Translation parity across every current resource bundle, mojibake, local-debug-URL leakage, key-label localization, and common Simplified/Traditional Chinese cross-script checks run in `npm run check`.
- Playwright desktop/mobile E2E tests use local API interception to verify OAuth popup completion and disconnect, active-task recovery, report persistence after reload, large URL-result pagination, three-language report switching, Search Analytics evidence, keyboard tab navigation, viewport overflow, and browser console stability without contacting external sites.
- Dedicated `server/gsc-search-analytics.js` service for Search Analytics validation, Google requests, row normalization, and previous-period orchestration.
- Dedicated GSC configuration storage and Google service modules for encrypted local/Neon persistence, OAuth refresh, account identity, Sites, Sitemaps, Search Analytics, and URL Inspection.
- Dedicated server route modules for health/metrics, current-session data lifecycle, GSC/OAuth, and audit-job list/create/run/control/delete endpoints.
- A dedicated audit-job store owns memory jobs, Neon persistence, page checkpoints, leases, stale-worker recovery, session retirement, and deletion tombstones.
- Pure scan parsers isolate input detection, sitemap XML, robots rules, canonical/meta/hreflang, noindex, and internal-link extraction from network orchestration.
- A scan fetcher owns timeout, public-DNS verification, pinned dispatchers, and controlled redirect tracing.
- A scan runner owns sitemap recursion, page inspection, recursive internal discovery, checkpoints, report assembly, and scan limits.
- Structured data validation and scan-level diagnosis/report scoring live in dedicated domain modules.
- A unified issue model normalizes scan, Google, and search-visibility findings into Issue -> Evidence -> Fix -> Verify objects with confidence and explainable priority scoring.
- Report coverage summaries state scan limits, Google connection state, URL Inspection sampling, PageSpeed/CrUX usage, and conclusions the report cannot safely make.
- Search Console is optional for the core technical audit; local sitemap, robots, canonical, hreflang, structured-data, and HTML diagnostics run before any Google connection.
- Persistent Scan, Google, Issues, URLs, History, and Settings views, with paginated URL findings and state-preserving Google diagnostics.
- Workspace views expose ARIA tab semantics and support Left/Right/Home/End keyboard navigation.
- URL findings can be filtered by severity, issue type, text, Sitemap/internal/GSC/Inspection source, and historical change state; CSV, summary, and standalone HTML exports include loaded URL Inspection plus Search Analytics evidence.
- URL finding rows, filters, source/change counts, pagination, and filtered exports are isolated in `src/components/UrlFindingsPanel.jsx`.
- Scan summary, issue diagnosis, and shared report badges/statistics are separated into focused report view components.
- Sitemap inventory, recursive discoveries, internal-link graph filters, and graph CSV export are isolated in `src/components/UrlStructureView.jsx`.
- Scan progress, pause/resume/stop controls, and elapsed-stage runtime details are isolated in `src/components/ScanRuntimePanel.jsx`.
- Scan creation, active-job recovery, polling, terminal transitions, and runtime state live in `src/hooks/useAuditRunner.js`.
- Scan input and option state live in `src/hooks/useScanSettings.js`; the request contract is built by the tested `src/scan-settings.js` helper.
- Scan launch/runtime controls and the Settings view are isolated in `src/components/ScanSetupPanels.jsx`.
- Retained-task search, pagination, report opening, deletion, and refresh state live in `src/hooks/useRetainedJobs.js`.
- Search Console status, selected property, imported/API rows, and privacy-reset remounts live in `src/hooks/useGscWorkspace.js`.
- Current reports, browser history, retention limits, and comparison baselines live in `src/hooks/useReportHistory.js`.
- Google controls, retained/browser history, and report result views are assembled by focused workspace components rather than `main.jsx`.
- Google URL-set differences and structured-data/Rich Results diagnosis use dedicated domain modules and focused report components.
- URL Inspection queue/result orchestration and Googlebot log import/diagnosis live in dedicated Google workspace components with tested pure helpers.
- Search visibility/opportunity views and CSV, HTML, and text report exports are separated from the application entry point.
- History comparison separates introduced, resolved, worsened, improved, and persistent issues and warns when scan configuration changes may affect the result.
- Browser history persistence, retention limits, snapshot creation, and comparison deltas live in `src/history.js`; history, retained-job, and comparison views live in `src/components/HistoryPanels.jsx`.
- Standalone responsive HTML reports include scan scope, limits, configuration, summary, URL evidence, and available page-level Search Analytics metrics.
- Retained server reports support task ID/URL search, status filtering, true Neon pagination, expiry visibility, and confirmed deletion.
- Production responses include CSP, HSTS (Vercel), frame, referrer, permissions, and content-type protections. Browser write requests are origin-checked, and high-cost API routes are rate-limited per session and client IP.
- The Settings view reports server/browser data for the current session and can delete its Google connection, retained jobs, reports, checkpoints, leases, and soos-prefixed browser storage in one confirmed action.

## Requirements

- Node.js 20 or newer is recommended.
- npm.
- For Google Search Console API features, a Google Cloud OAuth client and access to the target Search Console property.

## Local Development

Install dependencies:

```bash
npm install
```

Run the app:

```bash
npm run dev
```

Default local URLs:

- Frontend: `http://127.0.0.1:5173/`
- API: `http://127.0.0.1:4177`
- API health: `http://127.0.0.1:4177/api/health`

If port `4177` is busy:

```powershell
$env:SOOS_API_PORT='4178'; npm run dev:api
$env:SOOS_API_PORT='4178'; npm run dev:web -- --port 5177
```

Build for production:

```bash
npm run build
```

Check API syntax:

```bash
node --check server/api.js
```

Run the full release gate:

```bash
npm run check:release
```

This runs the high-severity dependency audit and `npm run check`; when `DATABASE_URL` is set it also runs the read-only database status check.

The production build keeps Vite's chunk-size warning active at a 600 kB baseline. A larger warning should be treated as a release review item rather than ignored.

Health responses include a request ID, service version, timestamp, and process uptime. API errors also return a stable error code and request ID; include that request ID when investigating a production failure.

HTTP routing is split under `server/routes/`. `server/api.js` is a compact composition root for request security, session ownership, rate limiting, database initialization, and domain-service injection. Encrypted Search Console storage lives in `server/gsc-config-store.js`; OAuth and Google API calls live in `server/gsc-service.js`.

`GET /api/metrics` returns aggregate HTTP error rates, Google API failure rates, scan outcomes, and duration summaries. It does not include scanned URLs, Search Console properties, Google accounts, tokens, or error text. On Vercel these metrics cover only the current Serverless instance since its cold start; use an external log or metrics backend for cross-instance history and alerting.

The main workspace supports keyboard-visible focus, skip navigation, screen-reader status/error announcements, reduced-motion preferences, and responsive layouts down to 320px. `npm run check` includes accessibility contract checks alongside the API, unit, and production-build gates.

## Configuration

Runtime Google Search Console config is stored locally in `.soos-gsc.json` when no database is configured. This file may contain OAuth tokens and is intentionally ignored by Git.

When `DATABASE_URL` is configured, soos stores each browser session's Search Console connection in Neon/Postgres instead of `.soos-gsc.json`. This is the recommended path for public Vercel deployments because different visitors need separate Google authorizations and Serverless Functions cannot persist local files between deployments.

`.env` is for deployment helpers, the shared Google OAuth app, and the database connection:

```env
SOOS_PUBLIC_BASE_URL=https://your-deployed-domain.example
DATABASE_URL=postgresql://...
GOOGLE_OAUTH_CLIENT_ID=your-google-oauth-client-id
GOOGLE_OAUTH_CLIENT_SECRET=your-google-oauth-client-secret
SOOS_TOKEN_ENCRYPTION_KEY=generate-a-long-random-value
SOOS_TOKEN_ENCRYPTION_KEY_PREVIOUS=
```

Visitors do not enter OAuth Client ID or Client Secret. The deployment owner configures one Google OAuth app on the server, and each visitor connects their own Google account from the UI.

Older installations may still use a server-side `SOOS_GSC_ACCESS_TOKEN`, but the public multi-user flow should use OAuth refresh tokens instead. Manual access tokens expire quickly and do not identify or isolate visitors.

`SOOS_TOKEN_ENCRYPTION_KEY` is recommended for production. soos encrypts stored access and refresh tokens with AES-256-GCM and records a non-secret key ID with each ciphertext. If the variable is omitted, the Google OAuth Client Secret is used as a legacy fallback.

Token encryption key rotation:

1. Generate a new random value and set it as `SOOS_TOKEN_ENCRYPTION_KEY`.
2. Move the previous value to `SOOS_TOKEN_ENCRYPTION_KEY_PREVIOUS`. Multiple historical keys may be comma-separated.
3. Redeploy. Connections are decrypted with the matching historical key and rewritten with the new primary key when they are next used.
4. Keep previous keys for at least the 90-day inactive-connection retention window, then remove them after confirming old connections have expired or been used.

OAuth authorization state expires after 10 minutes and is consumed before exchanging the authorization code. A successful OAuth callback rotates the browser session and moves the Neon connection to the new session. Disconnect always removes the stored connection and rotates the session even when Google token revocation cannot be confirmed.

## Google Search Console OAuth

Deployment setup:

1. Create or select a Google Cloud project.
2. Enable Google Search Console API.
3. Configure OAuth consent screen and add test users if the app is still in testing mode.
4. Create a Web application OAuth Client ID.
5. Add an authorized redirect URI for the host you are using. It must end with `/api/gsc/oauth/callback`.
6. Set `GOOGLE_OAUTH_CLIENT_ID` and `GOOGLE_OAUTH_CLIENT_SECRET` on the server.

Visitor flow:

1. Enter the exact Search Console Property URL.
2. Click `Connect Google Search Console`.
3. Choose the Google account that has access to the property.
4. If Google shows an unverified-app warning, open the advanced option and continue to soos after confirming you are using the expected soos domain.
5. Continue through the soos sign-in screen.
6. Select the permission to view Search Console data for verified sites, then continue.
7. Return to soos. The connection summary refreshes automatically; if it does not, close the popup and click `Connect Google Search Console` again.

After OAuth connects, soos loads the Search Console properties available to that Google account. Select a property from the list to switch between URL-prefix and Domain properties without retyping the exact property identifier.

soos requests Search Console read-only access plus basic Google account identity (`openid email profile`) so the UI can show which Google account is connected. Existing connections created before this scope was added may need to reconnect once before the email appears.

After OAuth succeeds, the callback page notifies the main soos window and tries to close itself. Disconnect removes the local/Neon connection and attempts to revoke the Google OAuth token.

When Search Console is connected, soos automatically loads the submitted sitemap list for the selected property. Switching properties clears Search Analytics and URL Inspection data from the previous property before loading the new sitemap status. Sitemap matching is exact apart from URL fragments, default ports, and hostname letter case; protocol, path case, trailing slashes, and query parameters remain significant.

CSV import is a fallback for users who do not connect Search Console. It is hidden after OAuth connects so imported and live API data cannot be mixed accidentally.

Property URL examples:

- URL-prefix property: `https://www.example.com/`
- Domain property: `sc-domain:example.com`

## Deployment

GitHub Pages can host only the static frontend build. It cannot run `server/api.js`, so full API features such as crawling, Search Console OAuth callback, Search Analytics, and URL Inspection will not work on GitHub Pages alone.

Recommended deployment options:

- Static frontend on GitHub Pages plus a separate Node API host.
- Full app on a platform that supports Node services, such as Render or a self-hosted VPS.
- Vercel, using the included Serverless Function adapter in `api/index.js`.
- Netlify, after adapting the API into Netlify Functions.

For production OAuth, add the deployed API callback URL in Google Cloud.

### Self-hosted VPS

On a VPS or any long-running Node host, soos can run without Vercel. Use a process manager such as systemd, PM2, Docker, or your preferred supervisor, and put Nginx/Caddy/Apache in front of the app for HTTPS.

Recommended setup:

1. Install Node.js `^20.19.0` or `>=22.12.0`.
2. Clone the repository and run `npm ci`.
3. Copy `.env.example` to `.env` and set `SOOS_PUBLIC_BASE_URL`, `GOOGLE_OAUTH_CLIENT_ID`, `GOOGLE_OAUTH_CLIENT_SECRET`, and `SOOS_TOKEN_ENCRYPTION_KEY`.
4. Set `DATABASE_URL` to Neon, Supabase, RDS, or a self-hosted Postgres database if you want multi-user OAuth isolation, retained reports, and resumable background jobs.
5. Run `npm run db:migrate` and `npm run db:status` when `DATABASE_URL` is configured.
6. Run `npm run build`.
7. Start the API with `npm run dev:api` or `node --env-file-if-exists=.env server/api.js`.
8. Serve `dist/` from the same origin or proxy the frontend and `/api/*` API through the same public HTTPS host.

Notes:

- Without `DATABASE_URL`, soos stores Search Console config in `.soos-gsc.json` and jobs in process memory. This is acceptable for single-user local/private use, but not for public multi-user deployment.
- With `DATABASE_URL`, the same database-backed session isolation, OAuth token encryption, retained reports, checkpoints, and worker leases used on Vercel also work on a VPS.
- Set `SOOS_PUBLIC_BASE_URL` to the exact public HTTPS origin so OAuth redirect URLs, cookie security, and origin checks match production.
- Do not enable `SOOS_ALLOW_PROXY=1` unless the deployment is private and the configured proxy enforces its own network boundary.

### Vercel

This project includes `vercel.json` and a Vercel API adapter at `api/index.js`.

Recommended Vercel settings:

- Build Command: `npm run build`
- Output Directory: `dist`
- Install Command: `npm install`

Set these Environment Variables in Vercel Project Settings:

```env
SOOS_PUBLIC_BASE_URL=https://your-vercel-domain.vercel.app
DATABASE_URL=postgresql://...
GOOGLE_OAUTH_CLIENT_ID=your-google-oauth-client-id
GOOGLE_OAUTH_CLIENT_SECRET=your-google-oauth-client-secret
SOOS_TOKEN_ENCRYPTION_KEY=generate-a-long-random-value
SOOS_TOKEN_ENCRYPTION_KEY_PREVIOUS=
```

Run `npm run db:status` to inspect the current Neon schema without changing it. It reports pending migrations, required tables, validated constraints, required indexes, and malformed-row counts. After creating a Neon restore branch or point-in-time recovery reference, run `npm run db:migrate`, then require `db:status` to report `ready: true`. The API also applies pending idempotent migrations automatically on its first database-backed request.

Notes:

- Vercel Serverless Functions do not persist `.soos-gsc.json`; set `DATABASE_URL` to save each visitor's Search Console connection in Neon.
- Search Console Property URL is entered in the UI. It is not required as a Vercel environment variable.
- OAuth Client ID and Client Secret are deployment secrets. Visitors never enter them in the UI.
- Each visitor's encrypted refresh token is scoped to the browser session cookie and saved separately in Neon.
- Browser sessions and inactive Neon GSC records expire after 90 days. Disconnect rotates the session cookie, removes the saved connection, and attempts to revoke Google access.
- Session cookies are `HttpOnly` and `SameSite=Lax`, and become `Secure` on Vercel or an HTTPS public base URL. Configure `SOOS_PUBLIC_BASE_URL` to the exact deployed origin for strict browser write-origin checks.
- Scan targets and every redirect destination must resolve only to public IP addresses. Direct requests pin the verified DNS result to reduce SSRF and DNS rebinding risk.
- Scan proxies are disabled by default. `SOOS_ALLOW_PROXY=1` is intended only for a trusted local deployment where the configured proxy is responsible for enforcing its own DNS and network boundary; do not enable it on the public Vercel deployment.
- Without `DATABASE_URL`, background audit jobs use in-memory state and are best-effort on serverless platforms.
- With `DATABASE_URL`, background job ownership, progress, request settings, and completed reports are retained in Neon for 7 days. Refreshing the page restores the active task.
- Page inspection results are checkpointed to Neon every 10 URLs. If a serverless worker stops mid-scan, soos marks the task as interrupted and automatically resumes from the last completed batch. At most the unfinished batch is repeated.
- Sitemap discovery is checkpointed before page inspection, so a resumed task does not re-fetch completed sitemap files or already saved page results.
- The browser drives the worker through `/api/audit-jobs/:id/run`. Each request claims an atomic Neon lease and processes at most one 10-URL batch, preventing duplicate work when Vercel routes requests to different instances.
- Pause and stop take effect between checkpoint batches; an in-flight batch is allowed to finish before the saved task state changes.
- The Retained Neon Tasks panel lists tasks owned by the current browser session. Completed reports can be opened, recoverable jobs can continue, and deletion also removes checkpoint batches.
- Repeated scans of the same site are retained as separate browser-history versions. Comparison reports identify newly introduced URL issue types and resolved URL issue types.
- If `/api/gsc/status` returns `Not Found`, confirm the deployed branch includes `api/index.js` and `vercel.json`, then redeploy. The Vercel rewrite maps `/api/:path*` to `api/index.js`.

Search Analytics notes:

- Page dimension rows feed GSC opportunities, Search Visibility, and CSV export.
- Query, Page + Query, Country, and Device dimensions are displayed in the Search Analytics panel for exploration.
- Page + Query rows also generate lightweight opportunities for high impressions with low CTR, top rankings with almost no clicks, rankings in positions 4-10, page-two rankings, and pages spread across many queries.
- These Page + Query opportunities also feed the Issues Fix Plan, so keyword opportunities can be prioritized beside crawl, indexability, canonical, and structured-data findings.
- Page + Query analysis flags likely keyword cannibalization when multiple pages receive a meaningful share of visibility for the same query.
- Similar Page + Query terms are clustered by normalized intent; branded, local, navigation, informational, and topic queries are distinguished to reduce cannibalization false positives.
- Brand, location, and clustering-exclusion terms can be customized per Search Console property and are stored only in the current browser.
- Page + Query rows can be exported as a keyword opportunities CSV.
- Opportunity cards and CSV exports include the date-window evidence, minimum impression threshold, CTR benchmark, confidence upper bound, and competing-page share when applicable.

PageSpeed Insights notes:

- The PageSpeed panel appears in a completed scan report and keeps Google Lighthouse lab data separate from soos lightweight HTML performance checks.
- The selected URL and user-supplied API key pass through the soos API to Google only when the user starts a test. The key is not written to reports, history, logs, `.env`, or Neon.
- Enable the PageSpeed Insights API for Lighthouse results. Dedicated CrUX data is optional and off by default; enable Chrome UX Report API only if you choose to load that field-data source. The same session-only key can be used when both APIs are enabled in its Google Cloud project.
- Dedicated CrUX results show daily-updated 28-day p75 field data, collection dates, and explicit page-to-origin fallback. PageSpeed's legacy field-data copy remains separate because Google has announced its removal.
- Google documentation: [Get Started](https://developers.google.com/speed/docs/insights/v5/get-started), [runPagespeed API](https://developers.google.com/speed/docs/insights/rest/v5/pagespeedapi/runpagespeed), and [lab vs field data](https://developers.google.com/speed/docs/insights/v5/about).
- Chrome documentation: [CrUX API](https://developer.chrome.com/docs/crux/api/).
- Previous-period comparison loads the immediately preceding date range with the same number of days and explains click, impression, CTR, and average-position changes.
- Comparison results identify newly visible and lost dimension rows and can be exported with both date ranges, current values, previous values, and deltas.

URL Inspection notes:

- URL Inspection imports Google coverage, robots, fetch, canonical, sitemap/referrer, mobile usability, and rich results signals when available.
- The diagnosis cards highlight not-indexed states, discovered-not-crawled URLs, duplicate/alternate pages, soft 404s, canonical mismatches, mobile issues, and missing discovery signals.
- The priority queue shows unique candidates, inspected and remaining totals, estimated remaining 25-URL batches, Google quota context, and sources omitted by the current scan/GSC configuration.
- Selecting a history comparison prioritizes URLs with worsened severity, newly introduced issues, and pages absent from the previous page snapshot. Legacy history still prioritizes issue regressions without guessing clean new pages.
- URL set comparison uses the URLs included in the current audit, so configured scan limits and truncation also define its sitemap scope.
- Internal-link orphan findings cover only pages completed in the current audit; older saved reports without link data suppress those findings.

Canonical and hreflang notes:

- `canonical` remains the primary normalized target used by URL comparisons; `canonicalDeclarations` preserves each HTML or HTTP-header declaration as supporting evidence.
- When HTML and HTTP `Link` header canonicals disagree, the report keeps both sources and prioritizes the URL for Google inspection.
- Hreflang checks operate on the raw server response and validate language syntax, duplicate declarations, target reuse, self-reference, reciprocal links, robots access, and target canonical alignment.

Structured data notes:

- Enable Page content checks to parse JSON-LD and run local structured data validation.
- Page content, canonical, hreflang, noindex, links, and JSON-LD checks use the server response HTML. They do not execute JavaScript or inspect the rendered DOM.
- soos parses top-level objects, arrays, and `@graph` nodes, then checks syntax, local `@id` references, common Google-required fields, and recommended enhancements.
- The rule set covers common Article, Product, Review, Breadcrumb, FAQ, LocalBusiness, Video, Recipe, Event, JobPosting, Course, Dataset, SoftwareApplication, ProfilePage, QAPage, discussion post, ItemList, Movie, employer rating, fact check, image licensing, vacation rental, MathSolver, Organization, and WebSite markup.
- Nested checks cover addresses, event and job locations, employers, authors, comments, answers, offers, ratings, dates, prices, counts, and ordered list positions.
- The UI shows validation coverage per discovered type. Types without a Google-specific rule remain parseable and are labeled as parse-only.
- Name, URL, and image consistency checks are diagnostic hints. Confirm warnings with Google's Rich Results Test because lazy-loaded images and rendered content may not appear in the fetched HTML.
- Current rules follow the Google Search Central structured data documentation: https://developers.google.com/search/docs/appearance/structured-data/search-gallery
- Book Actions use a separate feed rather than ordinary page markup and are outside this crawler's current scope. Vehicle Listing is omitted because Google ended support in January 2026.

Googlebot log notes:

- Import Nginx/Apache Combined logs, Cloudflare or Vercel JSON/NDJSON exports, or CSV/TSV logs from the report.
- Raw log lines are parsed locally in the browser and are not uploaded or stored in Neon.
- Only unique IPs from requests with a Google crawler user agent are sent to `/api/googlebot/verify`.
- The server rejects private IPs and verifies Google crawlers with reverse DNS, a trusted Google hostname suffix, and matching forward DNS.
- Diagnostics compare verified requests with the current sitemap scan and highlight HTTP errors, repeated server failures, query URLs, static assets, robots-blocked URLs, sitemap gaps, and spoofed Googlebot user agents.
- Large files are limited to the first 200,000 lines and DNS verification is limited to 100 unique public IPs per request.
- Verification follows Google's official guidance: https://developers.google.com/search/docs/crawling-indexing/verifying-googlebot

## Release Checklist

CI runs the dependency audit and build on Node.js 22. The browser job uses Ubuntu 24.04 for Playwright 1.58.2. When changing the runner or Playwright, verify that `npx playwright install --with-deps chromium` and both Chromium projects pass on a clean runner.

When functionality, setup, deployment, or user-facing behavior changes:

1. Update `README.md` if usage or configuration changes.
2. Update `CHANGELOG.md` with the release or unreleased changes.
3. Run:

```bash
npm run check
```

4. Before publishing a release, run:

```bash
npm run check:release
```

5. Commit changes.
6. Tag releases with semantic versions such as `v0.1.0`.
