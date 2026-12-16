---
name: privco-mcp-search-skill
description: >
  Add-on playbook for the PrivCo MCP server: identify private companies (one name or a whole
  list), pull their financials (revenue, EBITDA, employees, funding rounds, valuations, M&A,
  owners, people), search and build lists, find recent funding rounds and M&A deals across
  companies, build comps sets, and present a company as a dashboard or one-pager, plus the
  traps that waste calls or mislabel numbers (estimated figures, valuation source, PE flags,
  full state names, industry vs keyword). Use for "look
  up <company> in PrivCo", "X's revenue / valuation", "find companies that…", "build a list
  of…", "comps for…", "recent rounds / PE deals in…", "map this list to PrivCo", "company
  dashboard for…". Includes a glossary of PrivCo terms and worked tool-call examples.
---

# PrivCo MCP Search

The tools come from the PrivCo MCP server. Their prefix is whatever the connector was
registered as (`mcp__privco-data-mcp__*` in a standard local setup); the tool names below
are the same everywhere. If no PrivCo tools are available, tell the user to add the
connector `https://mcp.privco.com/mcp` and sign in with their PrivCo account (API access
must be enabled on it).

Extra files in this skill (read only when the task needs them; over MCP each is
`skill://privco-mcp-search-skill/references/<file>`):
- `references/examples.md`: worked tool calls as JSON for the usual requests (list by industry,
  state and revenue; theme + ownership; one company's financials; comps; recent funding rounds;
  PE acquisitions; people at companies; mapping a list; an investor's portfolio).
- `references/glossary.md`: PrivCo terms and output fields (ids, PICS, round labels and funding
  types, PPP, `deal_role`, `percent_acquired`, `"--"` deal values, growth rates, points and
  allowances).
- `references/presentation.md`: dashboards, one-pagers and comps tables.

The server also carries a full field reference (resource `privco://docs/usage-guide`) and
user-started prompts (`company_dashboard`, `research_company`, `discover_companies_by_criteria`,
`top_companies_by_valuation`, `recent_funding_query`). If the user started one of those
prompts, follow it together with the rules below.

## Financial data rules: read before quoting any number

PrivCo covers private companies, where many figures are estimates. A user who puts a number
in a memo or a deck must be able to tell what it is.

1. **Label estimates.** Every row from `financials` and `revenue_financials` carries
   `is_estimated`; `profile` carries `latest_revenues_is_estimated` next to `latest_revenues`.
   Mark each estimated value "(est.)" in prose, tables and charts. `null` means the source
   was not recorded: don't call that value reported. Ratios such as `EBITDA Margin` and
   `Rule of 40` are computed by PrivCo: call them derived.
2. **Give the year and the currency** with every figure: `latest_revenues_year`,
   `latest_employees_year`, the row's `column` (the fiscal year) and `currency`. Do not
   convert a non-USD figure silently.
3. **Valuation comes only from `vc_deals`.** `profile` has no valuation field. Rows are
   newest first. Keep rows whose `target_company_id` is the company itself (the others are
   deals where it was the investor), pass `ppp: "exclude"`, and take the newest row with a
   non-empty `valuation`; quote it with its round and date. Debt rounds usually carry no
   valuation. `vc_deals` returns 50 rows per page by default: if `meta.total_pages` is above 1
   and you found no valuation, ask for `page: 2`. If no row has one, say "no valuation on record". Never fill the gap with a
   number you computed and present it as PrivCo's. Public companies have no valuation or
   market cap in PrivCo.
4. **Total funding can include debt.** `profile.total_funding` counts debt rounds too (a
   single loan facility can be the whole figure). Check `funding_type` in `vc_deals` and say
   so, or break it down.
5. **`index_pe_backed` / `index_vc_backed` are not ownership.** "Yes" means the latest round
   or deal involved a PE firm (often a minority stake or a loan), or that the latest event was
   an equity round. For "who owns it now" read `profile.ownership`: quote its `label` and
   `sentence` (the same answer as privco.com), with `parent` / `controller` for detail;
   `null` = not computed, say "ownership not on record". `owner[]` is only the named owner
   rows. For lists use the `ownership.current` filter (`pe_direct`, `pe_via`, `family`,
   `employee`, `public`, …): `profile.ownership.category` is that same value.
6. **Separate sources.** Cite PrivCo with the profile link (`permalink`) and the data year.
   Anything from the web or your own arithmetic (CAGR, revenue per employee, a multiple) is
   labeled as such, never blended into PrivCo's figures.
7. **Shapes.** Dollar values are strings (`"3150000000"`): parse them. Growth rates are
   percent (`"5.0000"` = 5 %). `financials` / `revenue_financials` rows are
   `{column, title, value, currency, is_estimated}`, where `column` is the year as a string.
   `profile.investors[]` repeats investors across rounds: dedupe.
8. **`financials` and `revenue_financials` return one page per call** (50 rows by default,
   `limit` up to 100), and a long history is cut off without notice. Ask for one line item
   with `title` (`"Revenues"`, `"EBITDA"`, `"Employees"`), and when `meta.total_pages` is
   above 1 ask for `page: 2`.

## Which tool for what

| The user wants | Call | Example |
|---|---|---|
| a list described in words | `search_intent` → the tool it names | Workflow 0 |
| companies by industry / place / size / ownership | `company_search` | examples 1, 2 |
| one company's numbers | `match` → `profile` → `financials` / `vc_deals` / `ma_deals` | example 3 |
| companies like X, comps | `company_similar` (→ `company_search` to page) | example 4 |
| funding rounds across companies (recent, by stage, by sector) | `funding_search` | example 5 |
| M&A deals across companies (PE buyers, by sector, by size) | `deal_search` | example 6 |
| who runs a company | `people` | example 7 |
| contacts by role at many companies, emails | `people_search` → `company_contact` / `investor_contact` | example 7 |
| map a list of names or websites to PrivCo | `identification` per row | example 8 |
| an investor, its portfolio and exits | `match` → `general_profile` → `vc_deals` / `ma_deals` with `profileType: "investor"` | example 9 |

There is no investor search (a list of investors by criteria): say so rather than approximating
it with `company_search`.

## Tool inventory (19 tools)

**Identify (name or details → profile id)**
- `match`: strict name and/or website lookup; up to 20 rows, no confidence score. Good for a
  clean, known name or domain (the domain is the most reliable). `includeCityState: true`
  separates same-name companies. It silently misses variants ("Stripe, Inc.", "stripe.io").
- `identification`: fuzzy, multi-signal resolver with a confidence score. Takes `name` (required)
  plus any of `url`, `dba`, `aka`, `fn` (legal name), `address`, `city`, `state`, `zip`,
  `country`, `phone`, `industry`, social / LinkedIn URLs, `reference_id`. Each row has
  `mapped_profile_id`, `mapping_strength` (0–10: **5+ strong, 3–4 weak**; only 3+ returned;
  empty list = no match), and `match_summary` / `mismatch_summary` explaining the score.
  Each lookup that matches costs points.
- **Rule:** `match` first for a clean name; **fall through to `identification`** when it
  returns nothing or visibly wrong rows, and use `identification` straight away for messy or
  external data (CRM exports, prospect lists) or when you need a confidence to act on.

**Discover (criteria → list)**
- `search_intent`: **call first when the user describes a list in words.** Returns `target`
  (the search tool to call, `match` with `request.name` when the text only names one company,
  or null), `request` (`{filters}` for it), `applied`,
  `not_applied`, `dropped_filters`, optional `name_matches`, optional `note`. Costs points.
  **Always tell the user every item in `not_applied` and `dropped_filters`**: the list is not
  narrowed by them. `target: null` → build filters by hand (Workflow B).
- `company_search`: filters on location, industry, keyword, revenue, EBITDA, valuation,
  funding, employees, year founded, growth, latest funding year, ownership. 50 rows per page by
  default (`limit` up to 100): read `meta.limit_per_page`, `meta.total_results` and
  `meta.total_pages`, and tell the user the total. One point per 50 rows returned.
- `people_search`: contacts. `filters.associatedIds` (1–500 company ids) gives the people at
  those companies (an empty or over-500 list returns 400; investor contacts never match it).
  Default is company contacts; to find investor contacts use `investorOnly: true`.
  `seniorityLevels` takes exactly `C-Suite`, `Director`, `Vp`, `Manager`, `Staff` (one
  unknown value such as `"C-Level"` drops the whole list silently). `filters.boxes` adds
  Must / Any / Exclude chips (see "People search: Must / Any / Exclude").
  `roles` (any of `ceo`, `founder`, `owner`, `chair`, `president`, `managing_partner`,
  `partner`, `managing_director`, `executive_director`, `board`, `cfo`, `coo`, `cto`, `cmo`,
  `cro`, `cio`, `chro`, `general_counsel`; exact lower case) finds people by the role read from
  the whole job title: use it for "founders", "CEOs", "owners" instead of `queryJobTitles`.
  For founder AND CEO, put two `role` chips in `boxes.must`; never send `roles` and role chips together.
- `funding_search` (rounds) and `deal_search` (M&A): need the `funding_search` /
  `deal_search` permission on the account; without it approximate with `company_search` +
  per-company `vc_deals` / `ma_deals`. Their rows name companies (`companyName` +
  `companyUrl`, or `buyers[]` / `targets[]` with `urlSlug`) but carry **no profile id**:
  resolve a company with `match` before `profile`. `timestamp` in the rows is Unix seconds;
  `deal_search` `totalInUsd` is `"--"` when the value was not disclosed.
- `company_similar`: peers of one company. **Use it for every "like / similar to / peers of /
  comparable to" ask.** Up to 10 algorithmic peers (`source: "peer"`), then criteria matches
  (`source: "criteria"`, US-HQ only); `meta.criteria.filters` can be passed to
  `company_search` to page or refine. One point per 50 rows returned.
- `industry_keyword` (keyword autocomplete) and `industry_pics` (industry codes).

**Enrich (profile id → data)**
- `profile`: company record: latest revenue (+ year, estimate flag), employees, total funding,
  growth rates, `ownership` (rule 5), `status[]` (Acquired, Dissolved, Integrated, Subsidiary,
  IPO Filed, Bankruptcy Filed / Exited, …), `ipo[]`, `bankruptcy[]`, current `tickers[]`,
  `naics[]` / `sic[]`, founders, contact summary, investors, competitors (editorial, often
  empty), subsidiaries, `similar_companies`. `profileType` is `company`, `investor` or
  `advisor` (lowercase).
- `general_profile`: investors, advisors and other non-company profiles.
- `financials` (all line items by year, see rule 8) and `revenue_financials` (revenue only).
- `retirement_plans`: the company's 401(k) / pension plans from Form 5500 filings
  (participants, plan assets, employer contributions), newest year first; a headcount and
  payroll signal for private companies. Empty = no filing on record.
- `vc_deals` (funding rounds, valuations: rule 3), `ma_deals` (M&A as target, buyer or seller:
  each row's `deal_role` says which, so "its acquisitions" = `Buyer` rows), `people` (executives
  and board as `{title, name, email, phone}`, plus rows titled `Founder`, and `Investor` /
  `Owner` rows that name firms, not people). With `profileType: "investor"`, `vc_deals` / `ma_deals` list the deals the
  investor took part in.

**Reveal a contact**
- `company_contact` / `investor_contact` take the `hash` from a `people_search` row
  (`associatedType` says which). `profile.contacts[]` has no hash. Each reveal uses a contact
  credit: don't call speculatively.

**Contact details are personal data**
Emails, phones and LinkedIn URLs (from a reveal, `people` or `profile.contacts[]`) identify real
people. Reveal or list only the people the user asked about, for a business purpose (outreach,
recruiting, deal or investor research). Show them to the user, but keep them out of public or
shared outputs (published pages, shared docs, posts) and other tools unless the user asks. Never
use them to find a person's home address, family or personal accounts; decline a request whose
aim is not business contact. The first time contacts appear in a conversation, tell the user
once, briefly: lawful use is theirs (e.g. CAN-SPAM, TCPA, GDPR / CCPA), and anyone can ask for
removal at https://www.privco.com/privacy-policy/remove.

## Search vocabulary: industry, keyword, ownership

`search_intent` maps the user's words to these for you; use this section to check its
`request`, to fill in what it put in `not_applied`, and to build filters by hand.

### Industry and keyword: look them up, never guess

| | Industry (PICS) | Keyword |
|---|---|---|
| What | ~80 broad buckets ("Software & Internet Services", "Food & Beverage Producers", "Banks") | specific tags ("Payments", "Fintech", "Generative AI") |
| Look up | `industry_pics()` with no query returns the whole list: call it once and reuse it | `industry_keyword(query="payment")` matches by word prefix and returns `[{id, name}]` |
| Filter | `industry: {rawIndustries: [name]}` or `{selection: [id]}`; any of the list | `keyword: {rawKeywords: [name], condition: "should"}` or `{selection: [id], …}` |

- Use names exactly as the lookup returns them. A word that is not in the list (for example
  "Software" as a keyword) silently returns 0.
- A keyword query can return nothing ("yogurt"): try a shorter stem or a related word
  ("dairy"), then fall back to the industry. Tell the user which term you used.
- `condition: "should"` = any of the keywords (wider), `"must"` = all of them (narrower).
- Industry and keyword together are ANDed. For a theme like "payments software", start with
  the keyword alone and add the industry only if the list is too broad.
- `company_search.query` matches company **names**, not descriptions: don't use it for a topic.

### Ownership: who owns the company now, and what happened to it

Use `filters.ownership` for any ownership wording. Each part is ANDed with the rest of the
search. Within a part, `only` = any of the values (`attributes` = all of them), and `exclude`
drops a company holding any of them. A company with no stored value is kept by `exclude`
and never matched by `only`. Use these labels when you tell the user what you filtered on;
they are the ones the PrivCo web search shows.

`ownership.current` (today's owner, one per company):

| Value | Label |
|---|---|
| `independent` | Independent |
| `individual`, `family`, `employee`, `management` | Owned by people: an individual / a family / employees / management |
| `investor_pe` | Investor-backed with a PE investor (minority, not control) |
| `investor_vc` | Investor-backed without a PE investor (VC, angels, others) |
| `pe_direct` | PE-owned directly |
| `pe_via` | PE-owned as an add-on (through a PE-owned company) |
| `corporate_owned` | Subsidiary of another company |
| `public` | Public, no controlling owner |
| `government` | Government-owned |
| `nonprofit` | Non-profit |
| `closed` / `absorbed` | No longer operating: closed down / integrated into its buyer. Its `profile` carries `operated_until` (last year it ran as its own business) when the end year is on record |

Aliases: `pe_owned` = `pe_direct` + `pe_via`; `backed` = `investor_pe` + `investor_vc`.

`ownership.history` (what happened at any time; `match: "all"` to require every value):
`acquired` (acquired at some point), `pe_acquired` (bought by a PE firm, any time; broader than
"bought directly": also PE-formed companies and minority-vs-majority cases), `pe_bought_directly`
(bought by a PE firm directly, no add-ons: the mark the `pe_bought_directly` tick reads),
`went_public` (IPO), `filed_ipo`, `formerly_vc`, `formerly_pe_backed`, `formerly_pe_owned`
(PE period has ended), `formerly_public` (taken private), `bankruptcy`.

`ownership.timeframe` (status over time): per status `now` (today), `formerly` (had it
before, not today) or `ever` (now or formerly). Statuses: `pe_owned` (PE-owned directly or
as an add-on; `ever` also counts any company a PE firm bought directly at some point),
`investor_backed` (Investor-backed (not owned): minority investors, nobody controls it);
`pe_investor: true` narrows `investor_backed` to a PE minority investor; `pe_bought_directly: true`
narrows `pe_owned` to platform acquisitions (a PE firm bought control of the company itself: no
add-ons without a buyout of their own, no minority stakes). Both statuses must
hold when both are set. Labels: "PE-owned: ever (now or formerly)", "Investor-backed (not
owned), has a PE investor: formerly (not today)", and so on.

`ownership.attributes`: `sec_filed`, `multinational`, `platform` (a PE platform that buys
add-ons). `ownership.hasParent`: `true` / `false`.

How the usual words map:

| The user says | Filter |
|---|---|
| PE-owned, owned by private equity | `current.only: ["pe_owned"]` |
| PE-backed | `current.only: ["pe_owned", "investor_pe"]` (owned or minority PE) |
| VC-backed, venture-backed | `current.only: ["backed"]` |
| family-owned, employee-owned, owned by an individual | `current.only: ["family"]` / `["employee"]` / `["individual"]` |
| taken private and still private | `history.only: ["formerly_public"]` + `classification.types: ["Private"]` |
| independent (no controlling owner, no investors) | `current.only: ["independent"]` |
| not institutionally backed (no PE owner, no investors) | `current.exclude: ["pe_owned", "backed"]` + `classification.types: ["Private"]`; this **includes subsidiaries**: add `"corporate_owned"` to `exclude` if the user means stand-alone companies |
| subsidiary, owned by a corporate | `current.only: ["corporate_owned"]` |
| ever PE-owned, acquired / bought by a PE firm, PE-acquired | `timeframe: {pe_owned: "ever"}` (now or before) |
| formerly PE-owned (no longer) | `timeframe: {pe_owned: "formerly"}` |
| PE platform acquisition (any time), bought directly by a PE firm, PE buyouts without add-ons | `timeframe: {pe_owned: "ever", pe_bought_directly: true}` |
| never bought by a PE firm directly (no PE platform acquisition) | `history.exclude: ["pe_bought_directly"]` (not `pe_acquired`, which also drops companies the tick leaves out) |
| ever / formerly PE-backed (a PE minority investor) | `timeframe: {investor_backed: "ever", pe_investor: true}` / `"formerly"` |
| ever / formerly VC-backed or investor-backed | `timeframe: {investor_backed: "ever"}` / `{investor_backed: "formerly"}` |
| never PE-owned | `current.exclude: ["pe_owned"]` + `history.exclude: ["formerly_pe_owned", "pe_acquired"]` |
| PE platform companies | `attributes.only: ["platform"]` |

- Prefer `ownership` to the older `inclusionExclusion.pe` / `.vc` flags, which test the
  latest round or deal (rule 5), not the owner.
- Public / private / state-owned / non-profit as a company type is `classification.types`
  (`"Private"`, `"Public"`, `"State Owned"`, `"Non-Profit"`).
- Search rows don't carry the ownership answer: to tell the user who owns a given company,
  read `profile.ownership` (rule 5).

### Must / Any / Exclude: combine and negate any criterion

`filters.boxes = {must, any, exclude}` holds chips `{kind, value}` and is ANDed with the other
filters. Use it whenever the request mixes "must", "any of" and "not", or negates a keyword,
industry or location (the older fields can't exclude those).

- **must**: the company has every chip. At most one `industry` (a company has one).
- **any**: at least one chip of **each group** present. Industry + keyword are one group (the
  topic); location, company type, ownership and contacts are each their own group. "Fintech or payments in
  Texas or California" = `any` [keyword 281, keyword 523, location Texas, location California].
- **exclude**: none of the chips; a company with no value for that field stays in.
- Kinds: `industry` / `keyword` (ids from `industry_pics` / `industry_keyword`), `location`
  (`{type: "state", value: "Texas"}`, `{type: "city", value: "Austin, TX", radius: "25mi"}`),
  `company_type`, `owner` (an `ownership.current` value), `history`, `attribute`, `has_parent`
  (`true`), `pe_owned` / `investor_backed` (`now` | `formerly` | `ever`, with `directly` /
  `pe_investor`), `flag` (`pe` | `vc` | `subsidiary`), `has_contacts` (`true`: PrivCo holds a
  contact), `key_person` (`ceo` | `founder` | `owner`, exact lower case; one group with
  `has_contacts`, so `any` [ceo, founder] = either, `must` = both).
- "Companies with a CEO / founder / owner contact": `filters.keyPeople: ["ceo", "founder"]` (any
  of them), the same as `any` key_person chips; never send both.
- A bad chip answers 400 (unknown kind or value, two industries in `must`, an unknown city): fix
  the chip, don't drop it, or the search runs wider than asked.

### People search: Must / Any / Exclude

`people_search` takes `filters.boxes = {must, any, exclude}` of chips `{kind, value}`, ANDed with
the other filters, with the same box rules as `company_search`: `must` = every chip, `any` = at
least one chip of each group present (industry + keyword are one group), `exclude` = none (a
contact with no value stays in). A chip about a company filters the contact's associated company
or investor.

- Kinds: `industry` / `keyword` (ids from `industry_pics` / `industry_keyword`), `location`,
  `company_type`, `seniority` (`C-Suite`, `Director`, `Vp`, `Manager`, `Staff`, exact),
  `department` (the 18 page labels, exact: e.g. `Finance`, `Human Resources`,
  `Information Technology`), `flag` (`pe` | `vc` | `subsidiary`), `role` (the `roles` keys:
  a person can hold several, so two roles in `must` = both).
- On an **investor contact**, `industry` / `keyword` mean its **portfolio** companies; `flag` is
  never true for one, and `company_type` `Private` also matches investor contacts.
- Seniority and department are one per contact: put several in `any`, not `must` (0 rows).
- The company-only kinds (`owner`, `history`, `attribute`, `has_parent`, `pe_owned`,
  `investor_backed`) and lower-case labels (`"director"`, `"VP"`) are refused: fix the chip.

## Filter traps

1. **`location.state` needs the full name.** `"New York"`, not `"NY"` (silently 0 hits), even
   though results show `"hq_state": "NY"`.
2. **`industry` and `keyword` are different vocabularies**: look both up (section above).
3. **`keyword.condition` is required** (`"should"` = any, `"must"` = all), or the call returns 400.
4. **`inclusionExclusion: {pe: "include"}` means the latest round or deal involved PE**, not
   PE ownership (rule 5); use `ownership.current` instead. Either way, filters restrict; drop
   one at a time to debug an empty result.
5. **Sorting.** `sorting.field` is one of `name | state | employee | industry | yearFounded |
   totalFunding | revenueGrowthRate1 | revenueGrowthRate3 | hasContact | revenue | valuation |
   latestFundingYear`. Missing values sort last.
   `valuation` counts valuations from the last 3 years only (`latestValuation.ignoreLimit: true`
   for all). `latestEbitda` filters but does not sort.
6. **`includeMissing: true`** on a range adds companies with no value: leave it off for
   "revenue over X".
7. **Closed companies are included by default.** For operating companies (most prospect or
   target lists) add `{"ownership": {"current": {"exclude": ["closed", "absorbed"]}}}`. Skip it
   for history questions (acquired, bankruptcy, formerly …), `timeframe` formerly / ever, or an
   `only` owner filter.
   `search_intent` does not add it.
   **Totals differ from privco.com unless the defaults match.** The web company search starts with
   Private only and leaves out No longer operating; `company_search` starts with every company type
   and includes them (both are US companies). To reproduce a count a user saw on privco.com, send
   `classification.types: ["Private"]` + `ownership.current.exclude: ["closed", "absorbed"]`; with
   the same filters the totals are identical.
8. **`deal_search.isPeDeal`** (any value) disables `targetsIsPeBacked`, `targetsIsVcBacked` and
   `buyersAllOfType`. Use one approach per query.
9. **`deal_search` order** is relevance when `query` is set, else newest first; pass `sorting`
   for a fixed order.
10. **Recent rounds and deals: use `timestamp.relative`, do not compute unix timestamps.**
    `funding_search` and `deal_search` take `filters.timestamp.relative` = `last_7_days | last_30_days |
    this_month | last_month | last_3_months | this_year`. The server resolves it in New York time on every
    run and it replaces `timestamp.min` / `max`; each "last N days" counts today as one of the N days.
    Use `min` / `max` (Unix SECONDS, never milliseconds) only for fixed dates or calendar quarters.

## Search rows leave out the numbers

`company_search` rows carry `id`, `name`, `state`, `industry`, `url`, `keywords[]`,
`classification`, `revenueGrowthRate1/3`, `latestEbitda`. They do **not** carry revenue,
valuation, total funding, year founded, owners, city or summary: call `profile` (and
`vc_deals` for valuation) for the rows you present. Each `profile` call uses one unique-profile
allowance, so for long lists fetch only the rows the user will see and say so.

## Workflows

### 0. A list described in words (start here)
```
search_intent(text="PE-owned software companies in Texas founded after 2005")
→ call request.target with filters=request.filters (+ page, sorting, the closed/absorbed exclusion)
→ tell the user not_applied + dropped_filters
→ refine by hand if asked (industry_keyword, wider ranges, another sort)
```
People at the companies found: `people_search(filters={associatedIds: [ids]})`.

### A. One company: identify and pull the data
```
match(name|website)  → no/odd rows? identification(name, url, city, state…)
profile("company", id)                         → snapshot, owners, estimate flags
financials(id, title="Revenues"|"EBITDA"|"Employees")   → series; page 2 if total_pages > 1 (rule 8)
vc_deals("company", id, ppp="exclude")         → rounds + valuation (rule 3)
ma_deals("company", id)                        → acquisitions and exits
people("company", id)                          → leadership (when asked)
```
Report with the financial data rules: years, currency, (est.) labels, valuation with date or
"none on record", ownership from `ownership.label` + `sentence`, source link.

### B. Criteria by hand (when `search_intent` gives `target: null`)
```
industry_keyword(query="fintech")  → confirm keyword terms
company_search(filters={location: {selection: [{type: "state", value: "New York"}]},
                        industry: {rawIndustries: ["Software & Internet Services"]},
                        revenue: {min: 10000000},
                        ownership: {current: {exclude: ["closed", "absorbed"]}}},
               sorting={field: "revenue", order: "desc"})
→ profile() for the rows you present
```

### C. Top N by valuation
```
company_search(filters={latestValuation: {min: 1000000000}},
               sorting={field: "valuation", order: "desc"})   → row order is the ranking
vc_deals("company", id, ppp="exclude") for the first N only → valuation + date (rule 3)
```

### D. Recent funding ("raised over $X in year Y")
`company_search(filters={latestFundingYear: {min: Y}, funding: {min: X}})`. `funding` is the
**cumulative** total and `latestFundingYear` the most recent round, so confirm round size and
date with `vc_deals` before saying "raised $X in Y". With the permission, `funding_search`
answers round questions directly; for a rolling window ("last 30 days", "this month") set
`filters.timestamp.relative` (gotcha 10) instead of computing dates. Call shapes: example 5 in
`references/examples.md`; PE acquisitions with `deal_search`: example 6.

### E. Comps / peer set
```
company_similar(profileId, limit=25)   → peers first, then criteria matches
profile() for the peers you keep (one unique profile each), financials(title=...) if a trend is needed
→ table: company, HQ state, latest revenue (year, est.), employees, 1y / 3y growth,
  owner, latest valuation (date) or "—"
```
Say how the set was formed (PrivCo peers vs criteria) and keep (est.) labels. Layout:
`references/presentation.md`.

### F. Map a list of companies to PrivCo
For each row call `identification` with every field the list has (name, website, city, state,
country, phone). Accept `mapping_strength` 5+; show 3–4 as "possible match" with
`match_summary` / `mismatch_summary` for the user to confirm; an empty result is "not in
PrivCo". Return the user's rows with `mapped_profile_id`, the PrivCo name and the strength.
Each matched lookup costs points: confirm before running a large list.

## Presenting

For a dashboard, one-pager, tear sheet or comps table, read `references/presentation.md`
first. It sets the layout, the labels for estimates and sources, and what not to invent.

## When a tool returns an error

Errors are `isError: true` with `{success: false, error, status, code, retryable}`. Branch on
`code`:

- `quota_exceeded` (403): an allowance is used up; the message names it, the usage, the limit
  and the reset date. Tell the user that; never retry.
- `subscription_expired` (403): the API subscription is out of term. Stop and tell the user.
- `unauthorized` (401/403): bad key or a missing permission (`funding_search`, `deal_search`).
  Stop; never retry.
- `rate_limited` (429): back off, then retry.
- `bad_request` (4xx): fix the arguments from the message; don't retry unchanged.
- `not_found` (404): resolve the company again instead of retrying.
- `upstream_error` (5xx), `timeout`, `network_error`: one retry is reasonable.

A working tool list does not prove the credentials are valid; the first real call does.

## When this skill applies

Apply it to any PrivCo lookup, search, list, comps, financial pull or presentation done
through the MCP tools. Skip it when editing the `privco-data-mcp` server itself or calling the
PrivCo REST API directly.
