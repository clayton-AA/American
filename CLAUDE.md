# CLAUDE.md

Guidance for Claude (and developers) working in this repository.

## What this app is

The **American Air LLC Proposal Tool** — a web app that generates branded
**Preventative Maintenance Agreement (PMA)** proposals for commercial HVAC
customers as downloadable PDFs, and sends them for e-signature via DocuSign.

It is used by American Air's sales reps and GM. A rep selects the customer's
equipment, enters pricing, and the tool produces a polished multi-page PDF that
matches an on-screen live preview.

## Run & deploy

- **Node version:** 20.x (see `.nvmrc` / `.node-version`).
- **Install:** `npm install` (pulls `puppeteer-core` + `@sparticuz/chromium`).
- **Start:** `node server.js` (or `npm start`) → http://localhost:3000
- **No build step.** The front end is plain static HTML/CSS/JS served from
  `public/`. Editing `public/index.html` only requires a **browser refresh**
  (hard refresh / Ctrl+F5 to bust cache) — **not** a server restart.
- **Server changes** (`server.js`) **do** require restarting the Node process.
- **Hosting:** Render.com. Build = `npm install`, Start = `node server.js`.
  Render deploys from the Git repo, so changes only go live after commit + push.

## Architecture

Single-server, single-page app. There is no framework and no bundler.

- **`server.js`** — the entire backend in one Express file (~1570 lines):
  routing, ServiceTitan/DocuSign/Anthropic integrations, the PMA HTML template,
  the equipment catalog, and Puppeteer PDF rendering.
- **`public/index.html`** — the entire front end in one file (~2100 lines):
  markup, styles, and all client JS inline. Five tabs: New Proposal, Survey,
  My Proposals, Won Contracts, Dashboard. The Won Contracts tab lists
  status==='won' log entries (deal line from `wonOption`, renewal countdown
  from `expiresAt`, amber ≤90d / red overdue) with a per-contract notes
  textarea — debounced autosave to POST `/update-proposal-notes`, which
  stores `notes` on the log entry (5000-char cap, site or admin password).
- **`public/dashboard.html`** — standalone proposal dashboard view.
- **PDF generation** — Puppeteer renders the server-built HTML template to PDF.
  DocuSign signature/initial/date fields are placed using text **anchors**
  embedded in the PDF (e.g. `__custsign__`, `__custdate__`, `__repsign__`).

### Data storage (no database)

- `DATA_DIR` = `/data` if it exists (Render persistent disk), else the repo dir.
- `proposal_counter.json` — incrementing proposal number.
- `proposal_log.json` — record of every generated proposal + status.
- `pdfs/<proposalNumber>.pdf` — generated PDFs (used for DocuSign + re-download).

## Key server routes (`server.js`)

- `POST /auth`, `POST /admin-auth` — site/admin password gate.
- `GET /st-customers`, `/st-customer/:id`, `/st-equipment/:id` — ServiceTitan lookup.
- `POST /st-push-equipment` — push surveyed units into ServiceTitan.
- `POST /survey-read-tag` — AI reading of an equipment data-tag photo.
- `POST /generate` — build + render the proposal PDF (password-protected).
- `GET /download/:proposalNumber` — re-download a stored PDF.
- `POST /shield-report` — S.H.I.E.L.D. equipment age / replacement-forecast report.
- `POST /send-docusign`, `/resend-docusign`, `POST /docusign-webhook` — e-sign flow.
- `GET /my-proposals`, `/admin-data`, `POST /update-proposal-status`, `/delete-proposal`.

## Environment variables

Auth: `SITE_PASSWORD` (default `americanair`), `ADMIN_PASSWORD`, `PORT`.

ServiceTitan (optional — lookup self-disables if unset):
`ST_TENANT_ID`, `ST_APP_KEY`, `ST_CLIENT_ID`, `ST_CLIENT_SECRET`,
`ST_AUTH_URL`, `ST_API_BASE`.

DocuSign: `DOCUSIGN_ACCOUNT_ID`, `DOCUSIGN_INTEGRATION_KEY`,
`DOCUSIGN_USER_ID`, `DOCUSIGN_PRIVATE_KEY`.

AI tag reading (optional): `ANTHROPIC_API_KEY`, `TAG_MODEL`
(default `claude-haiku-4-5-20251001`).

Signed-proposal notifications (optional — email self-disables if unset):
`SMTP_USER` + `SMTP_PASS` (Google Workspace mailbox + App Password),
`SMTP_HOST`/`SMTP_PORT` (default `smtp.gmail.com`/465), `NOTIFY_CC`.
When the DocuSign completion webhook marks a proposal won, the selling rep
(`salesEmail` on the log entry) gets a plain-text email with the option,
price, and payment terms via `sendSignedNotification()`.

## ⚠️ Critical gotcha: equipment catalog must stay in sync

Equipment types are defined in **two** places that **must** match:

- Front end: `EQ_DATA` in `public/index.html` (drives the selectable cards).
- Backend: `EQ_CATALOG` in `server.js` (drives the PDF scope/schedule tables).

Every `id` offered in `EQ_DATA` **must** have a matching key in `EQ_CATALOG`.
If a customer selects an equipment type that exists only in `EQ_DATA`, the
server crashes with `Cannot read properties of undefined (reading 'name')`
during `/generate` (the error surfaces to the user as
"Error generating document: ...").

When adding a new equipment type, update **both** lists. `server.js` also
guards the lookups with `if (!eq) return '';` so an unknown id is skipped
rather than crashing — keep that guard in place.

Current ids (18, in sync): `rtu, split, mini, vrf, vav, reznor, mau, exhaust,
boiler, erv, backflow, waterheater, fancoil, chiller, heatpump, furnace,
airhandler, aconly`.

`aconly` (annual-only, defaultVisits 1, q hours 0) is the cooling-only
sibling of `furnace`: deliberately NO ST matcher — condenser+coil locations
keep auto-mapping to `split` (the 2-visit card); reps pick AC Only by hand
when the agreement is a once-a-year AC tune.

`mini` and `vrf` have `heads: true`: the card takes separate Condenser
(`qty`) and Heads (`heads`) counts, the calculator shows two hour rows
(`EQ_HOURS.<id>` = per condenser, `EQ_HOURS.<id>head` = per indoor head),
the payload carries `heads` on the equipment entry, and the PDF
schedule/scope show both counts (`totalUnits` adds heads). ST auto-load
can't tell heads from condensers — it sets both to the matched count
(1:1 assumption) for the rep to adjust. The flag is generic: any type can
opt in with `heads: true` plus an `EQ_HOURS.<id>head` entry.

`furnace` (annual-only, defaultVisits 1) and `airhandler` have NO standalone
ST matcher on purpose: their records route through the split-component
grouping. The collapse step treats a location with no condensers AND no coils
as having nothing to pair — its furnaces become standalone `furnace` units
and its air handlers standalone `airhandler` units (unit records retagged).
Locations with condensers or coils keep folding all components into split
systems.

**Exception — the `custom` pseudo-type** (front end only, `custom: true` in
`EQ_DATA`): the rep types the equipment name into the card
(`state.custom.label`, sent as `label` on the equipment payload entry). It has
**no** `EQ_CATALOG` entry on purpose — `eqDisplayName()` in `server.js` renders
it as a plain line item on the covered-equipment schedule (label is
HTML-escaped there), and the scope-checklist section skips it via the existing
`if (!eq)` guard. ServiceTitan/survey auto-select loops must `if (e.custom)
return;` so they don't wipe the rep's entry, and the survey type dropdown
excludes it.

## Front-end conventions (`public/index.html`)

- **`refresh()` is the central hub.** Nearly every input change calls it; it
  rebuilds the live preview and is the right place to hook "on any change"
  behavior (auto-save is wired here).
- **`toast(msg, type, opts)`** — user notifications (`type`: info/error/success).
- **Auth** is held in `sessionStorage.sitePassword` and sent as the
  `x-site-password` header on API calls.
- **`localStorage` persistence keys** (all `aa_*`):
  - `aa_draft_v1` — auto-saved in-progress New Proposal (customer fields,
    1-year pricing, additions/exclusions, equipment selection). Restored on
    load; cleared by "Clear all fields"; never saved when the form is empty.
  - `aa_calc_v1` — cost-calculator assumptions.
  - `aa_survey_v1` — Survey tab unit list.
  - `aa_inp-sales-name` / `aa_inp-sales-phone` / `aa_inp-sales-email` —
    per-rep details, persisted across proposals.
- Equipment selection lives in the `state` object keyed by equipment id:
  `{ active, qty, visits }`.
- Pricing: only the **1-year** column has inputs (`p-1-q/s/a`); the 3- and
  5-year columns are **computed** display cells (`p-3-*`, `p-5-*`) via
  `calcPriceTable()` (3yr = 97%, 5yr = 95% of 1yr).
- **Plan toggles** (`planEnabled {q,s,a}`, pills above the price grid): control
  which service options a proposal offers. Disabled plans are dimmed in the
  grid, zeroed in `getPriceTable()` (which also sends `enabled` flags), and
  omitted from the preview and the PDF pricing table (`buildHTML` filters
  columns). `createDSEnvelope({plans})` computes the price-checkbox x
  positions from the enabled-column layout — the hand-tuned 3-column values
  (224/372/515) are kept exactly when all three are on. Plan keys are stored
  on proposal-log entries; `/resend-docusign` recovers them from the log so
  checkboxes line up with the stored PDF. At least one plan must stay enabled.
- **Deleting proposals:** the My Proposals tab uses `deleteMyProp()`
  (optimistic remove + Undo toast, server delete on toast timeout). The name
  `deleteProp()` is TAKEN by the dashboard script block later in the file —
  function declarations share the global scope across script blocks, so a
  same-named function in block 1 is silently overridden.
- **PDF preview:** `generate(true)` posts the same `/generate` payload with
  `preview: true` — the server renders the identical PDF but uses
  `peekNextProposalNumber()` (no counter consumed), saves no file, and writes
  no log entry. The PDF is parked in the in-memory `previewCache` (10-min
  TTL) and the response is `{previewToken}`; the client opened the tab
  synchronously inside the click (popup blockers), wrote a "building…"
  interstitial into it, and navigates it to `GET /preview-pdf/:token`, which
  serves the PDF inline. Do NOT navigate popups to blob: URLs — Chrome
  restricts opener-initiated blob navigation and it shows a blank page.
- **Local PDF rendering works:** `launchBrowser()` in `server.js` falls back
  to the installed desktop Chrome on Windows dev machines (Render/Linux keeps
  the @sparticuz/chromium build), so `/generate`, previews, and SHIELD
  reports can be exercised locally.
- **Dashboard insights row:** win rate (won ÷ won+lost), top sold option
  (most common `wonOption` plan+term combo), avg sold $/yr, and avg
  sold-vs-quoted delta (sold price vs that option's `formState` quoted price).
  All computed client-side in `renderDashboard()` from the (search-filtered)
  proposal list.
- **Auto-win from DocuSign:** `/send-docusign` and `/resend-docusign` store
  the created `envelopeId` on the log entry (without this the webhook can
  never match — it was dead code before). On an `envelope-completed` Connect
  event, `/docusign-webhook` reads the customer's checked checkbox tabs
  (from the payload, else via the DocuSign recipients API with
  `include_tabs=true`), maps Q/SA/A + 1/3/5yr labels to
  `wonOption {plan, term, price}` (price from `formState` math), records
  `paymentTerm` (monthly/service/upfront), sets status `won`, `signedAt`,
  `contractLength`, `frequency`, and `expiresAt` (signing date + term — the
  renewal-radar hook). If no tab data is reachable it still marks won,
  just without an option. Webhook gotcha: the global `express.json()`
  parses the body before the route's `express.raw` — parse `req.body`
  by shape, never assume a Buffer.
- **Smart Signal** (replaced SHIELD Base+ 2026-12-14): a toggle section on
  the New Proposal form (`ss-on`, `ss-stats`, `ss-stat-price` default 289,
  `ss-show-monthly`, `ss-monthly` default 24.99; state `smartSignalOn`,
  math `smartSignalCalc()`). Building 36 (Alarm.com) smart thermostats +
  monitoring: editable per-thermostat install price and monthly price; the
  "show monthly" checkbox swaps the PDF's monthly card between the $ figure
  and a "quoted separately" card with no $. `SS_STANDALONE_MONTHLY = 99.99`
  (defined in BOTH files — keep in sync) is struck through next to the
  quoted monthly when the quoted rate beats it ("your rate with a SHIELD
  agreement"). Payload `smartSignal {stats, statPrice, statsTotal,
  showMonthly, monthly}` on both send paths; stored on the log entry; PDF
  renders it as its OWN PAGE after the signature page — never before
  page 3, or the hand-tuned DocuSign tab coordinates shift — explainer
  grid (`.ss-grid`) + "Simple Pricing" cards (`.ss-price-*`), built AFTER
  `aoRows` because it cross-references the add-ons page when devices are
  quoted. Persisted in drafts/formState as raw inputs (`ss {on, stats,
  statPrice, showMonthly, monthly}`) via `applySmartSignalState()`;
  `smartSignalOk()` blocks generate/DocuSign when on with missing numbers.
  Won cards show a Smart Signal line, plus legacy `basePlus` /
  `addonMonitoring` lines for proposals won before the switch (display
  only — all Base+ form/server code is gone).
- **Add-on devices:** quantity-based one-time smart devices (`ADDON_CATALOG`
  in index.html: sump pump controller $349, T-25 stat $198, heavy duty smart
  switch $125, in-wall light switch $69, water sensor $64, smart water valve
  & meter $679, automatic water shutoff valve $734, indoor camera $175,
  outdoor camera $375, solar powered camera $792). Prices are EQUIPMENT
  ONLY — the PDF page carries a bold "Pricing does not include labor to
  install" box (added 2026-12-14). Rows are built at startup by `buildAddonRows()` into
  `#ao-rows` (inputs `ao-<id>`) — it must run BEFORE `restoreDraft()`.
  Qty > 0 rows go in the payload as `addons [{id,label,price,qty}]` on both
  send paths; the server stores the array on the log entry and renders a
  line-item table (`.ao-table`) as its own page after the Base+ page — same
  rule: never before page 3. Persisted in drafts/formState as a qty map
  (`ao {id: qty}`) via `applyAddonsState()`; prices live only in the
  frontend catalog, the server renders whatever labels/prices arrive
  (escaped). The Won tab shows a device-count/total line when present.
  (The 2026-11 `ao-mon` $25/mo monitoring rider was removed 2026-12-14 —
  Smart Signal is the monitoring now; old log entries keep their stored
  `addonMonitoring` and still display on Won cards.)
- **Mark Won:** the Dashboard's Mark Won button opens a modal
  (`openWonModal()`) asking which plan/term the customer signed for; the
  choice is stored as `wonOption {plan, term, price}` on the log entry via
  `/update-proposal-status` (any non-won status clears it). The Sold KPI and
  the won card's value chip prefer `wonOption.price` ($/yr) over the pre-sale
  `annualValue`. Price prefills from `formState` 1-year prices × the 3/5-yr
  discounts and is editable for negotiated amounts.
- **Editing proposals:** `/generate` and `/send-docusign` payloads carry
  `formState` (built by `serializeForm()`, same `{fields, eq, plans}` shape as
  the `aa_draft_v1` draft), which the server stores on the log entry. The My
  Proposals ✎ Edit button (`editProposal()`) reloads that snapshot into the
  form — exact restore, including empty fields — and warns before replacing a
  dirty form. Generating afterward creates a NEW proposal number; the old one
  stays until deleted. Entries logged before this feature have no `formState`
  and get no Edit button.

## Conventions & cautions

- **Single-file front end and back end** — keep additions inline and consistent
  with the existing plain-JS style; do not introduce a build step or framework
  without discussion.
- **File integrity:** these two files are large and edited in place. A prior
  incident left `server.js` **truncated mid-file** (and a corrupt git index /
  stale `.git/index.lock`). After any large edit, verify with
  `node --check server.js` and confirm the file ends with the
  `app.listen(PORT, ...)` startup line.
- **PDF rendering depends on Chromium** via `@sparticuz/chromium`; the
  `/generate` and `/shield-report` routes won't work without it installed.
- **Secrets:** never commit real ServiceTitan/DocuSign/Anthropic credentials;
  they belong in environment variables (Render dashboard).

## Verifying changes

- `node --check server.js` after server edits.
- For front-end logic, the script blocks can be syntax-checked by extracting
  `<script>` contents and running them through Node's `vm`.
- There is no automated test suite; verify the `/generate` path manually with a
  proposal that includes at least one of every equipment type.
