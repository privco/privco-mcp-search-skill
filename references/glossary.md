# PrivCo terms and fields

Read this when a tool input or output uses a PrivCo term you need to explain or act on. The
financial data rules and the ownership vocabulary are in `SKILL.md`; this file does not repeat
them.

## Entities and ids

| Term | Meaning |
|---|---|
| Profile | One PrivCo record. `profile_type` / `profileType` is `Company`, `Investor` or `Advisor` (tool inputs take it **lowercase**: `"company"`). |
| `profile_id` / `profileId` / `id` / `mapped_profile_id` | The same PrivCo id under different names: `match` → `profile_id`, `identification` → `mapped_profile_id`, `company_search` rows → `id`. Pass it as a **string** to `profile`, `financials`, `vc_deals`, `ma_deals`, `people`, `company_similar`, and as a **number** inside `people_search.filters.associatedIds`. |
| Party without a profile | In `ma_deals` / `vc_deals` a party with `*_profile_id: "0"` (or `null` in `profile` lists) and `*_profile_type: "None"` is named in the deal but has no PrivCo profile: you cannot look it up by id. |
| `permalink` / `url` / `urlSlug` / `companyUrl` | The company's PrivCo page. Search rows carry the path (`/company/<slug>`); `profile` carries the full link. Cite it as the source. |
| `profile_classification` / `classification` | The company's current type (`Private`, `Public`, …); a company taken private reads `Private`. The `company_search` filter `classification.types` takes `Private`, `Public`, `State Owned`, `Non-Profit`. |

## Industries, keywords, places

| Term | Meaning |
|---|---|
| Industry (PICS) | PrivCo Industry Classification: one broad bucket per company ("Software & Internet Services", "Biotechnology"). Full list from `industry_pics()`. Shown as `industry` (profile, search rows), `industryName` (funding rows), `targetIndustries` (deal rows), `mapped_pic` (identification). |
| Keyword | Specific tags, several per company ("Fintech", "Payments", "Artificial Intelligence"). Look up with `industry_keyword(query=…)`. Shown as `keywords[]` / `industryKeywords[]`. |
| `location.selection[].type` | `state` (full name: `"New York"`), `city`, `city-name`, `region`; `radius` (`"25mi"`, 1–100 miles) widens a city. Results show the state as a postal code (`"NY"`). |

## Company figures

| Term | Meaning |
|---|---|
| `latest_revenues` (+ `_year`, `_currency`, `_is_estimated`) | Most recent annual revenue on record and its fiscal year. Not necessarily last year: always give the year. |
| `latest_employees` (+ `_year`) | Most recent headcount on record. |
| `revenue_growth_rate_1yr` / `_3yr`, `employee_growth_rate_*` | Growth in percent (`"20.0858"` = 20.1 %) over 1 or 3 years (the filter's `duration`). `null` = not enough history. Search rows: `revenueGrowthRate1` / `revenueGrowthRate3`. |
| `total_funding` | Cumulative funding on record, debt included (financial data rule 4). Filter: `funding`. |
| `latestFundingYear` | Year of the company's most recent round (filter and sort). |
| `latestValuation` (filter) / `valuation` (sort) | Latest valuation on record; only valuations from the last 3 years count unless `latestValuation.ignoreLimit: true`. To quote one, read `vc_deals` (rule 3). |
| `latestEbitda` | Latest EBITDA (filter only, not sortable). |
| `ownership` (profile) | The privco.com ownership answer: `label` ('PE-owned', 'Subsidiary of X', 'Family-owned', 'Investor-backed (minority stakes)', 'Independent', 'No longer operating', …), `sentence`, `category` (= the `ownership.current` filter value), `history[]`, `attributes[]`, `parent`, `top_parent`, `controller {type, name, stake, since}`, `investors {total, pe, vc, named[], more}`. `null` = not computed. |
| `status[]` (profile) | Lifecycle and structure labels: Acquired, Dissolved, Integrated, Formerly Public, IPO Filed, Bankruptcy Filed, Bankruptcy Exited, Subsidiary, Joint Venture, Brand / Division. |
| `ipo[]`, `bankruptcy[]` (profile) | IPO records (date, action e.g. 'Final (Went Public)', ticker, amount_raised, valuation) and bankruptcy filings (types e.g. 'Chapter 11', entered / exited dates, assets / liabilities ranges). |
| `owner[]`, `founder[]`, `former_name[]`, `subsidiary[]`, `competitors[]` | Names from the profile. `owner[]` lists named owner rows only: for who owns it, read `ownership`. `competitors[]` is editorial and often empty: for peers use `company_similar`. |
| `retirement_plans` | 401(k) / pension plans from Form 5500 filings: participants (`*_cnt`), assets and contributions (`*_amt`, USD), one filing per plan per year. |
| `is_estimated` | `true` PrivCo estimate, `false` reported (filings, the company, an authority), `null` source not recorded. |

## Funding rounds (`vc_deals`, `funding_search`)

| Term | Meaning |
|---|---|
| `round` (vc_deals) / `roundDescription` (funding_search) | Display label: a series letter (`"A"`, `"F"`: say "Series F", not "F"), a debt label (`"Debt Funding_financing"`), and so on. |
| `funding_type` / `fundingType` | Raw type: `"equity funding"`, `"debt funding_financing"`, `"PPP"`, grants. PPP = 2020–2021 US government-backed Paycheck Protection Program loans: drop them with `vc_deals(ppp="exclude")`. |
| `fundingTypes.selection` (funding_search input) | Fixed tokens: `equity_funding_any`, `equity_funding_seed_angel`, `equity_funding_incubator_university`, `equity_funding_A` … `equity_funding_H`, `debt funding_financing`, `grant or non-equityfunding`. |
| `investorTypes.selection` | Investor type names such as `"Venture Capital"`, `"Angel"`, `"Accelerator"`. |
| `total` / `totalInUsd` | Round size. `vc_deals.total` is in the row's `currency`; `funding_search.totalInUsd` is in USD. |
| `valuation` (vc_deals) | Valuation recorded for that round, when disclosed; empty when not. |
| `timestamp` | `funding_search` / `deal_search` rows: Unix **seconds**. `vc_deals` / `ma_deals` use `date: {year, month, day}` strings; `day` may be `""`. |

## M&A (`ma_deals`, `deal_search`)

| Term | Meaning |
|---|---|
| `deal_role` | The queried profile's role in the deal: `Target`, `Buyer` or `Seller`. "Its acquisitions" = `Buyer` rows; "it was acquired" = `Target` rows. |
| `price` / `valuation` / `price_component_cash` | Deal price, valuation and the cash part of the price, as recorded (empty when undisclosed). In `row.currency`. |
| `percent_acquired` | Stake bought; empty when not recorded. Below 100 is a partial stake, not a full acquisition. |
| `target[]`, `buyer[]`, `seller[]` | Parties (several buyers = a consortium). |
| `totalInUsd` (deal_search rows) | Deal value in USD, or the string `"--"` when undisclosed: never a number 0. |
| `isPeDeal` | Deals PrivCo marks as PE deals; check the buyer names before calling each row a PE buyout. Setting it switches off `targetsIsPeBacked`, `targetsIsVcBacked` and `buyersAllOfType` (filter trap 8). |
| `buyersAllOfType` | `Financial` (investment firms), `Private` or `Public` companies: every buyer must be of that type. |
| `targetsIsPeBacked` / `targetsIsVcBacked` | Target's latest-event PE / VC flag (rule 5), not its owner. |

## People and contacts

| Term | Meaning |
|---|---|
| `people` rows | `{title, name, email, phone}` for one profile: executives and board, and also rows titled `Founder`, `Investor` or `Owner` (an investor or owner is a firm, not a person). Same names can repeat under two titles. |
| `people_search` rows | Contacts with `hash` and `associatedType` (`Company` / `Investor`). |
| `seniorityLevels`, `departments` | Contact filters. Seniority: exactly `"C-Suite"`, `"Director"`, `"Vp"`, `"Manager"`, `"Staff"`. Departments: 18 labels such as `"Finance"`, `"Sales"`, `"Human Resources"`. One unknown value drops the whole list. The same labels are the `seniority` / `department` box chips. |
| `roles` | Contact filter: the role read from the job title, any of `ceo`, `founder`, `owner`, `chair`, `president`, `managing_partner`, `partner`, `managing_director`, `executive_director`, `board`, `cfo`, `coo`, `cto`, `cmo`, `cro`, `cio`, `chro`, `general_counsel` (exact lower case; `principal` refused). Two roles in `boxes.must` = both. Rows carry `roles` (up to 3). |
| `keyPeople`, `has_contacts`, `key_person` | `company_search` contact flags: companies where PrivCo holds a contact (`has_contacts` chip, `true`) or a contact in a key role (`keyPeople` / `key_person` chip: `ceo`, `founder`, `owner`, exact lower case; `founder` also counts curated founders). One Any group: any [ceo, founder] = either, must = both. Says only that a contact exists; reveal it with `people_search` + `company_contact`. |
| `yearLastSeen` | Last year the contact was seen at that company: filter `{min: <recent year>}` for current staff. |
| Reveal | `company_contact` / `investor_contact` turn a `hash` into email and phone; one contact credit each. |

## Matching (`identification`)

| Term | Meaning |
|---|---|
| `mapping_strength` | 0–10 confidence; only 3+ returned. 5+ strong, 3–4 weak ("possible match"). |
| `match_summary` / `mismatch_summary` | Pipe-separated reasons ("URL Domain Match", "Phone Mismatch"). Quote them when asking the user to confirm a weak match. |

## Costs and limits

| Term | Meaning |
|---|---|
| Points | API usage units: each search page, `search_intent`, `company_similar` and each matched `identification` costs points. |
| Unique profile | Each distinct company you open by id counts against the account's unique-profile allowance, once; `identification` never uses one. |
| Contact credit | One per successful contact reveal. |
| Page size | `company_search`, `people_search`, `funding_search`, `deal_search`, `vc_deals`, `ma_deals`, `financials`, `revenue_financials`: `limit` rows per page, 50 by default, up to 100 through the connector; read `meta.limit_per_page`, `meta.total_results`, `meta.total_pages`. Each page costs 1 point per 50 rows returned, rounded up; an empty page is free. |
