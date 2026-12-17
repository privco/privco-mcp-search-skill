# Changelog

All notable changes to the `privco-mcp-search-skill` are recorded here.
The skill teaches Claude how to use the
[`privco-data-mcp`](https://www.npmjs.com/package/privco-data-mcp) MCP
tools effectively; releases track significant updates to the documented
inventory, gotchas, and workflows.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Date format is `YYYY-MM-DD`.

## [Unreleased]

### Changed (with privco-data-mcp 1.9.16)

- `search_intent` can answer `target: "match"` with `request.name` when the text only names one company.

### Added (with privco-data-mcp 1.9.15: `company_search` contact flags)

- `company_search` contact flags: `has_contacts` and `key_person` (`ceo` / `founder` / `owner`) box chips, one Any
  group with each other, and the flat `keyPeople` list (= Any key_person chips; never both): box kinds in SKILL.md,
  glossary row. A flag says only that a contact exists; reveal it with `people_search` + `company_contact`.

### Added (with privco-data-mcp 1.9.14: `people_search` roles)

- `people_search` `roles` (18 role keys read from the job title) and the `role` box chip: tool map + box kinds in
  SKILL.md, glossary row. Two roles in `must` = both (founder-CEOs); never `roles` together with role chips.

### Added (with privco-data-mcp 1.9.12: `retirement_plans`, profile ownership / status / IPO / bankruptcy / PPP fields)

- Ownership comes from `profile.ownership` (label + sentence, the privco.com answer; `category` = the
  `ownership.current` filter value), not `owner[]` (named owner rows only). Rule 5, tool map, filter traps, the
  comps workflow and the dashboard header updated.
- `profile` tool map lists `status[]`, `ipo[]`, `bankruptcy[]`, `tickers[]`, `naics[]` / `sic[]`; new
  `retirement_plans` tool (Form 5500 401(k) plans). Glossary rows for all of them.


### Added

- `references/examples.md`: worked tool calls as JSON (each checked against the privco-data-mcp 1.9.8 input schemas)
  for a list by industry + state + revenue, a keyword theme + ownership, one company's financials / valuation / M&A,
  a comps set, recent funding rounds in a sector (`timestamp.relative`), PE acquisitions (`deal_search` `isPeDeal` vs
  `buyersAllOfType`), people at companies and contact reveals, mapping a list with `identification`, and an investor's
  portfolio.
- `references/glossary.md`: PrivCo terms and output fields: the id names per tool, parties without a profile, company
  type, PICS vs keyword, location types, latest revenue / employees / growth / funding / valuation fields, round labels
  and funding-type tokens, PPP, `deal_role`, `price` / `percent_acquired`, `"--"` deal values, `isPeDeal`,
  `buyersAllOfType`, `people` vs `people_search` rows, `mapping_strength`, points / unique profiles / contact credits /
  page sizes.
- `SKILL.md`: a "Which tool for what" map (request → tools → example); `funding_search` / `deal_search` rows carry no
  profile id (resolve with `match`), Unix-second `timestamp`, `"--"` deal value; `ma_deals` `deal_role`; `people` row
  shape; `vc_deals` / `ma_deals` with `profileType: "investor"`; no investor search. Description names funding-round and
  M&A searches.
- Gotcha 10 and workflow D: `funding_search` / `deal_search` `filters.timestamp.relative` (last_7_days, last_30_days,
  this_month, last_month, last_3_months, this_year; New York time, resolved by the server, replaces min/max) is
  preferred to computing unix timestamps for recent-window questions (privco-data-mcp, needs the api-nest release).

### Changed

- Ownership history: `pe_bought_directly` (the bought-directly tick's mark) documented; "never bought by a
  PE firm directly" maps to `history.exclude: ["pe_bought_directly"]`. `pe_acquired` is no longer described as
  "bought directly".

- **Totals vs privco.com** (privco-data-mcp 1.9.6, 2026-11-30): gotcha 7 explains that the web company search
  starts with Private only and operating only, `company_search` with all types incl. closed, and how to match them.

- **PE platform acquisitions** (privco-data-mcp 1.9.5, 2026-11-30): `ownership.timeframe.pe_bought_directly: true`
  narrows PE-owned to companies a PE firm bought directly (no add-ons without a buyout of their own, no minority
  stakes). Word map: "PE platform acquisition" / "bought directly by a PE firm" = PE-owned ever + the tick.

### Fixed

- Ownership word map: "independent" is `current.only: ["independent"]`; "not institutionally backed" (no PE owner, no
  investors) is a separate row that includes subsidiaries unless `corporate_owned` is excluded too. The old single
  row returned corporate subsidiaries (e.g. Venmo) as "independent".

### Added

- **Ownership status over time** (privco-data-mcp 1.9.4, 2026-11-30): `ownership.timeframe` = PE-owned and
  Investor-backed (not owned), each now / formerly / ever, with `pe_investor: true` for a PE minority investor.
  Word map: "ever PE-owned" / "acquired by a PE firm" = PE-owned ever; "formerly PE-owned"; "ever / formerly
  PE-backed" (minority) and "VC-backed"; "never PE-owned".
- **Financial data rules** (read before quoting any number): label estimates (`is_estimated`,
  `latest_revenues_is_estimated`; `null` = source not recorded), give year and currency, valuation only from the
  company's own `vc_deals` rows (newest non-empty, `ppp: "exclude"`, page 2 when needed, else "no valuation on
  record"), total funding can include debt, `index_pe_backed` / `index_vc_backed` are not ownership (use `owner[]` /
  `ownership.current`), keep web and computed figures apart, `financials` / `revenue_financials` return 20 rows per
  call (`title`, `page`; needs `privco-data-mcp` 1.9.1 for `page`).
- Workflows E (comps / peer set) and F (map a list of companies with `identification`).
- **Search vocabulary** section: how to look up industries (`industry_pics`, the whole list once) and keywords
  (`industry_keyword`, prefix match, what to do when nothing matches); the `ownership` filter with every
  `current` / `history` / `attributes` value and the label the PrivCo web search shows for it; a table mapping the
  usual words (PE-owned, PE-backed, VC-backed, family-owned, independent, subsidiary, ever / formerly PE-owned,
  taken private, platform) to filters; `inclusionExclusion.pe` described as the latest-event flag it is.
- `company_search` page size is per account (often 50 or 100, not a fixed 50): read `meta.limit_per_page` /
  `total_results` / `total_pages`.
- `references/presentation.md`: dashboard, one-pager and comps-table layout with estimates and sources labeled;
  replaces the pointer to the user-started `company_dashboard` prompt, which a model cannot start itself.
- Gotcha: `company_search` includes no-longer-operating companies (`closed` / `absorbed`) by default, unlike the
  web search; exclude them for operating-company lists.
- **`search_intent`** (19 tools): turns a list request in plain words into a ready search. Call it first for
  any list described in words, then call the tool named by `target` with `request`; always report
  `not_applied` and `dropped_filters`; build filters by hand when `target` is null. New Workflow 0
  ("describe → search_intent → target → refine") and the trigger phrase "build a list of…". Needs a
  `privco-data-mcp` release with the tool.
- `people_search` `filters.associatedIds`: people at 1–500 known PrivCo companies (ids from `match`,
  `identification` or `company_search`); investor contacts never match it.

### Changed

- Description: an add-on playbook on top of the PrivCo MCP server that names the financial-data tasks (revenue,
  valuation, comps, list mapping, dashboards); 824 → 608 characters.
- Removed for a skill served over MCP: the INSTALL.md pointer and the access/auth section (one line on adding
  the connector remains), the fixture / assertion-dataset section (internal QA), the `profileType` casing
  trap and the "unknown sort field is ignored" note (the tool schemas reject both now). SKILL.md 24 KB → 15 KB.

## [1.6.0] — 2026-11-02

### Added

- **`company_similar`** (18 tools): the tool for "similar to / peers of" asks. It returns peers first, then
  criteria rows ranked by description similarity, then industry + keywords, and `meta.criteria.filters` feeds
  `company_search`. Needs `privco-data-mcp` with the tool (next release after 1.6.2).
- `profile` / `general_profile` carry `similar_companies` (up to 10 peers with `score` + `reasons`).

## [1.5.0] — 2026-10-06

### Changed
- `company_search` sorts by `revenue`, `valuation` and `latestFundingYear` (PrivCo API, 2026-10-06).
  Workflow C ("top N by valuation") now sorts by valuation directly; the `totalFunding` proxy and the
  client-side re-rank are gone. The valuation sort counts only valuations from the last 3 years unless
  `filters.latestValuation.ignoreLimit` is true.
- An unknown sort field is ignored (default order) instead of a 400.
- Each search page costs one API point.

## [1.4.1] — 2026-07-07

Consolidation release. The `privco-data-mcp` server (v1.4.0) now ships the
deep reference and the guided workflows **inside its own MCP contract** — the
`privco://docs/overview` + `privco://docs/usage-guide` resources and five
built-in prompts (`company_dashboard`, `research_company`,
`discover_companies_by_criteria`, `top_companies_by_valuation`,
`recent_funding_query`). The skill's bundled copies were redundant and had
already drifted stale, so they are removed in favor of the server's
single-source, always-current versions.

### Removed

- **`references/usage_guide.md`** — superseded by the server's
  `privco://docs/usage-guide` resource, which is the corrected version:
  the bundled copy still marked `funding_search`/`deal_search` "coming
  soon" (they are live), described a non-existent `identification`
  `threshold` parameter, and carried a self-contradictory "top N by
  valuation" workflow (fixed in the resource to use `vc_deals`).
- **`references/dashboard_prompt.md`** — superseded by the server's
  `company_dashboard` prompt (same house dashboard design, and it also
  handles a company *name* input, not just a domain).

### Changed

- `SKILL.md` and `README.md` now point at the server's `privco://docs/*`
  resources and built-in prompts instead of the removed bundled files.
- `SKILL.md` de-staled: `funding_search` and `deal_search` are documented
  as **live but permission-gated** (require the matching or `everything`
  API permission; a key without it returns 403) rather than "coming soon".

## [1.4.0] — 2026-07-04

Remote-connector release. The PrivCo MCP server is now reachable two ways;
the skill documents both.

> Skill versions no longer track the `privco-data-mcp` npm package version:
> this release documents the hosted remote connector, which is live
> independently of the npm release cadence.

### Added

- **Remote connector documentation** — the hosted PrivCo MCP endpoint at
  `https://mcp.privco.com/mcp` (MCP Streamable HTTP + OAuth 2.1 sign-in
  with a PrivCo account; no API key in config files). `INSTALL.md` is
  restructured around the remote-vs-local choice with per-client steps
  for claude.ai, Claude Desktop, Claude Code, and ChatGPT (developer
  mode), plus a transport-aware troubleshooting table.
- **`references/dashboard_prompt.md`** — PrivCo's house company
  intelligence dashboard template: the standard `match → profile →
  financials → vc_deals/ma_deals → people` pull rendered as a single
  HTML dashboard widget (metric cards, revenue/headcount charts,
  valuation range bar, financial/profile/funding tables), with style
  rules and PrivCo-specific data-mapping notes. `SKILL.md` points to it
  for "present this company" requests.
- `SKILL.md` "Access & auth" section covering both transports and the
  tool-name-prefix note (same 17 tools either way).

### Changed

- The `match` vs `identification` decision rule now leads with **"when in
  doubt, prefer `identification`"** — the fuzzy, multi-signal,
  confidence-scored resolver — reserving `match` for the quick first try
  on clean, recognizable names/websites, and mandating the fall-through
  when `match` returns zero or wrong-looking rows.
- README quick-start prompt now **installs** the skill persistently
  (`git clone` into `~/.claude/skills/`) instead of just reading it into
  one session's context, and prefers the remote connector when no API
  key is provided.

## [1.3.3] — 2026-05-13

Initial public release. Matches the `privco-data-mcp@1.3.3` npm package.

### Tool coverage

- **All 17 tools** registered by `privco-data-mcp@1.3.3` are documented,
  grouped into four stages:
  - **Stage 1 — Entity resolution**: `match`, `identification`.
  - **Stage 2 — Discovery**: `company_search`, `people_search`,
    `funding_search`, `deal_search`, `industry_keyword`, `industry_pics`.
  - **Stage 3 — Enrichment**: `profile`, `general_profile`, `people`,
    `financials`, `revenue_financials`, `vc_deals`, `ma_deals`.
  - **Stage 4 — Contact reveal**: `company_contact`, `investor_contact`
    (each call consumes a contact-view credit on the account).
- The deliberate distinction between strict `match` and fuzzy/scored
  `identification` is called out with a decision-rule table in `SKILL.md`
  and a deeper per-field score-reading guide in
  `references/usage_guide.md`.

### Filter-semantics gotchas documented

These silent-failure modes are the highest-leverage content in the
skill. Each is documented in both `SKILL.md` (terse) and
`references/usage_guide.md` (with examples and "wrong vs right" diff):

- `location.state` requires the full state name (`"New York"`, not `"NY"`).
- `industry` vs `keyword` are distinct vocabularies — broad terms like
  `"Software"` belong in `industry.rawIndustries`, not in
  `keyword.rawKeywords`.
- `inclusionExclusion` is a requirement, not an addition
  (`{"pe": "include"}` means *must be* PE-backed).
- `sorting.field` enum is small — `latestValuation`, `latestRevenue`, and
  `latestEbitda` are **not** sortable; documented two-stage pattern.
- `revenue.includeMissing` quietly changes result composition.
- `keyword.condition` is **required** when the `keyword` filter is used
  (values `"should"` / `"must"`).
- `profileType` path param is lowercase only (`'company'`, `'investor'`,
  `'advisor'`).
- `people_search` returns Company-associated rows by default; pass
  `{"filters": {"investorOnly": true}}` to source Investor-associated
  rows.
- Contact-reveal hashes come from `people_search` row `hash` fields, not
  from `profile.contacts[]`.
- `deal_search.isPeDeal` suppresses `targetsIsPeBacked` /
  `targetsIsVcBacked` / `buyersAllOfType` when set.
- `deal_search` default sort = relevance if `filters.query` is set, else
  `timestamp desc`.
- `deal_search` response `totalInUsd` is the literal string `"--"` when
  missing (not null).
- POST endpoints return `201 Created`, not `200`.

### Workflows documented

- **Named-entity lookup**: `match → profile → vc_deals` (3–4 calls per
  entity for full enrichment).
- **Filter-criteria candidate discovery**: `industry_keyword →
  company_search → profile()` per candidate.
- **Top-N-by-valuation two-stage pattern** (the API filters by
  valuation but doesn't sort by it).
- **Recent-funding queries** with caveats about `latestFundingYear` vs
  cumulative `funding.min`.

### Coming soon

- `funding_search` and `deal_search` are documented for forward
  compatibility and will be released as expanded features. Until then,
  approximate via `company_search` with funding/deal filters +
  per-candidate `vc_deals` / `ma_deals`.
- Once released, both tools will require the API key to carry the
  matching permission (`funding_search` / `deal_search`, or
  `everything`).
