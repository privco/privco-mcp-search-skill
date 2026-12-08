# Worked search examples

Each example is the tool name and its arguments as JSON, in call order. Swap in the user's
values; keep the shape. `<id>` stands for a PrivCo id taken from an earlier call. For a list
described in words, `search_intent` usually builds these filters for you (Workflow 0 in
`SKILL.md`); use these to check its `request` or to build one by hand.

## 1. Companies by industry, state and revenue

"Private software companies in Texas with revenue over $50M, biggest first."

```json
company_search {
  "filters": {
    "industry": {"rawIndustries": ["Software & Internet Services"]},
    "location": {"selection": [{"type": "state", "value": "Texas"}]},
    "revenue": {"min": 50000000},
    "classification": {"types": ["Private"]},
    "ownership": {"current": {"exclude": ["closed", "absorbed"]}}
  },
  "sorting": {"field": "revenue", "order": "desc"}
}
```

Then `profile` for the rows you show (search rows have no revenue figure). Tell the user
`meta.total_results`. More states: add more `selection` entries (any of them matches).

## 2. A theme: keyword plus ownership

"PE-owned fintech companies founded after 2010."

```json
industry_keyword {"query": "fintech"}
```
```json
company_search {
  "filters": {
    "keyword": {"rawKeywords": ["Fintech"], "condition": "should"},
    "ownership": {"current": {"only": ["pe_owned"]}},
    "yearFounded": {"min": 2011}
  },
  "sorting": {"field": "employee", "order": "desc"}
}
```

Use the keyword name exactly as `industry_keyword` returned it. `pe_owned` already means a
current owner, so the closed/absorbed exclusion is not needed.

## 2b. Must / Any / Exclude: "PE-owned at any time, in health care or fintech, not consulting, never investor-backed"

```json
industry_pics {"query": "Health"}
```
```json
industry_keyword {"query": "Fintech"}
```
```json
company_search {"filters": {"boxes": {
  "must":    [{"kind": "pe_owned", "value": "ever"}],
  "any":     [{"kind": "industry", "value": 40}, {"kind": "industry", "value": 41}, {"kind": "keyword", "value": 281}],
  "exclude": [{"kind": "keyword", "value": 151}, {"kind": "investor_backed", "value": "ever"},
              {"kind": "owner", "value": "closed"}, {"kind": "owner", "value": "absorbed"}]},
  "classification": {"types": ["Private"]}}}
```

Health care industries and the fintech keyword share one `any` group (the topic), so a company
needs one of them; `exclude` drops consulting firms, anything ever investor-backed and companies
no longer operating. Ids come from the lookups, never from memory.

## 3. One company: snapshot, financials, funding, M&A

"Give me Acme's revenue history, latest valuation and acquisitions."

```json
match {"website": "acme.com"}
```
```json
profile {"profileType": "company", "profileId": "<id>"}
```
```json
financials {"profileId": "<id>", "title": "Revenues"}
```
```json
financials {"profileId": "<id>", "title": "EBITDA"}
```
```json
vc_deals {"profileType": "company", "profileId": "<id>", "ppp": "exclude"}
```
```json
ma_deals {"profileType": "company", "profileId": "<id>"}
```

`match` empty or wrong → `identification {"name": "Acme", "url": "acme.com"}`. Revenue-only
trend: `revenue_financials {"profileId": "<id>"}`. A call that returns 20 rows → repeat with
`"page": 2`. Valuation = newest `vc_deals` row for this id with a non-empty `valuation`.
Acquisitions it made = `ma_deals` rows with `deal_role: "Buyer"`; its own sale = `"Target"`.

## 4. Comps set

"Comparable companies to Acme."

```json
company_similar {"profileId": "<id>", "limit": 25}
```

More or narrower criteria matches: call `company_search` with `filters` set to the
`meta.criteria.filters` object from that answer (one filter changed if the user asks, e.g. a
wider revenue range), plus `"page": 2` and onward to page it.

Then `profile` (and `financials` with `title` when a trend is needed) for the peers you keep;
lay the table out per `references/presentation.md`.

## 5. Recent funding rounds in a sector

"Series A and B rounds in biotech in the last 30 days, largest first." Needs the
`funding_search` permission.

```json
funding_search {
  "filters": {
    "industry": {"rawIndustries": ["Biotechnology"]},
    "fundingTypes": {"selection": ["equity_funding_A", "equity_funding_B"]},
    "timestamp": {"relative": "last_30_days"}
  },
  "sorting": {"field": "totalInUsd", "order": "desc"}
}
```

Other windows: `last_7_days`, `this_month`, `last_month`, `last_3_months`, `this_year`. A fixed
period (a calendar quarter) uses `"timestamp": {"min": <unix seconds>, "max": <unix seconds>}`.
A theme instead of an industry: `"keyword": {"rawKeywords": ["Artificial Intelligence"],
"condition": "should"}`. Rows carry `companyName` and `companyUrl`, not a profile id: resolve a
company with `match {"name": …}` before calling `profile`.

Without the permission: `company_search` with `latestFundingYear: {"min": <this year>}` plus
the industry, then `vc_deals` per company to confirm the round and its date.

## 6. M&A by private-equity buyers

"PE acquisitions of healthcare services companies this year." Needs the `deal_search`
permission.

```json
deal_search {
  "filters": {
    "isPeDeal": true,
    "targetsIndustries": {"rawIndustries": ["Health Care Services"]},
    "timestamp": {"relative": "this_year"}
  },
  "sorting": {"field": "timestamp", "order": "desc"}
}
```

"Bought by financial buyers only", or combined with the target's PE / VC flag: drop `isPeDeal`
(it switches the others off) and use

```json
deal_search {
  "filters": {
    "buyersAllOfType": "Financial",
    "targetsIndustries": {"rawIndustries": ["Health Care Services"]},
    "totalInUsd": {"min": 100000000}
  },
  "sorting": {"field": "timestamp", "order": "desc"}
}
```

Deals of one named buyer: `"query": "<firm name>"` (matches buyer, seller and target names),
or resolve the firm and call `ma_deals {"profileType": "investor", "profileId": "<id>"}`.
`totalInUsd: "--"` = value not disclosed. Rows name the parties with `urlSlug`, not ids.

## 7. People at a company

Leadership of one company (no contact credit used):

```json
people {"profileType": "company", "profileId": "<id>"}
```

Contacts by role at one or many companies (up to 500 ids, e.g. the rows of example 1):

```json
people_search {
  "filters": {
    "associatedIds": [101, 102, 103],
    "seniorityLevels": ["C-Suite", "Vp"],
    "departments": ["Finance"]
  }
}
```

Then, only for the rows the user wants, one credit each:

```json
company_contact {"hash": "<hash from a people_search row with associatedType Company>"}
```

Partners at investment firms: `people_search {"filters": {"investorOnly": true,
"queryJobTitles": "Partner"}}` and `investor_contact` for the reveal.

"Not" and "any of" across criteria, with boxes: finance leaders at C-suite or VP level, in health
care or fintech companies, outside Texas, not at subsidiaries:

```json
people_search {"filters": {"boxes": {
  "must":    [{"kind": "department", "value": "Finance"}],
  "any":     [{"kind": "seniority", "value": "C-Suite"}, {"kind": "seniority", "value": "Vp"},
              {"kind": "industry", "value": 40}, {"kind": "keyword", "value": 281}],
  "exclude": [{"kind": "location", "value": {"type": "state", "value": "Texas"}},
              {"kind": "flag", "value": "subsidiary"}]},
  "yearLastSeen": {"min": 2025}}}
```

With `investorOnly: true`, the same industry / keyword chips find partners whose firm has portfolio
companies there.

Show the revealed details to the user with the one-time reminder from SKILL.md (lawful use is
theirs; removal at privco.com/privacy-policy/remove), and keep them out of shared outputs.

## 8. Identify a list of names or websites

One call per row, with every field the list has:

```json
identification {"name": "Acme Holdings", "url": "acme.com", "city": "Austin", "state": "Texas", "country": "United States"}
```

`mapping_strength` 5+ = match; 3–4 = possible match (show `match_summary` /
`mismatch_summary`); empty = not in PrivCo. Return the user's rows with `mapped_profile_id`,
the PrivCo name and the strength. Confirm the cost with the user before a long list.

## 9. An investor and its portfolio

```json
match {"name": "Example Capital Partners"}
```
```json
general_profile {"profileType": "investor", "profileId": "<id>"}
```
```json
vc_deals {"profileType": "investor", "profileId": "<id>"}
```
```json
ma_deals {"profileType": "investor", "profileId": "<id>"}
```

`vc_deals` lists the rounds it took part in (the target is each portfolio company);
`ma_deals` the deals where it was buyer or seller. There is no investor search tool:
`search_intent` returns `target: null` for "find investors that…".
