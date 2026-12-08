# Presenting PrivCo data

Read this before building a company dashboard, one-pager, tear sheet or comps table. The
financial data rules in `SKILL.md` still apply to every number shown.

## Data first, then layout

1. Pull with Workflow A (one company) or Workflow E (comps). For a time series call
   `financials` once per line item with `title` (`"Revenues"`, `"EBITDA"`, `"Employees"`):
   each call returns one page (50 rows by default), so ask for `page: 2` when `meta.total_pages` is above 1.
2. Keep these kinds of figures apart and label each:
   - **PrivCo, reported**: `is_estimated: false`.
   - **PrivCo, estimated**: `is_estimated: true`, shown with "(est.)".
   - **PrivCo, source not recorded**: `is_estimated: null`; don't call it reported.
   - **Computed by you** (YoY growth, CAGR, revenue per employee, margins you derive) or
     **from the web**: say so in the label or a footnote, with the source.
3. A missing figure stays missing: show "—" with a short note ("no valuation on record",
   "not disclosed"). Do not estimate it, and do not pull a sector multiple from memory to
   produce one. If the user asks for an illustrative valuation range, build it as a separate,
   clearly labeled scenario that states the multiples used and that they are not PrivCo data.

## Company dashboard / one-pager

Sections, in order:

1. **Header**: name, website, one line with industry · HQ city, state · founded year ·
   "Operated until <year>" when `profile.operated_until` is present (its figures are then history) ·
   PrivCo id. Ownership from `profile.ownership`: its `label` as a chip and its `sentence`
   under the header ("ownership not on record" when `null`), never from `index_pe_backed`.
   `status[]` items (Acquired, Bankruptcy Filed, IPO Filed, …) as small chips beside it.
2. **Key figures** (cards or a short table), each with its year and source label:
   - latest revenue (year, est. flag) and 1-year growth;
   - employees (year);
   - latest valuation from `vc_deals` with round and date, or "—";
   - total funding, noting when it includes debt;
   - EBITDA or EBITDA margin when PrivCo has it.
3. **Revenue and headcount history**: bars for revenue, a line for employees, years on the x
   axis, $M or $B on the y axis. Mark estimated years (lighter fill or hatching) and say so in
   the legend.
4. **Financial table**: Year | Revenue | YoY | EBITDA | Employees, with "(est.)" per cell where
   it applies.
5. **Funding history** from `vc_deals` (own rows only, PPP excluded): Date | Round | Type
   (equity, debt, grant) | Amount | Valuation | Investors. If there are no equity rounds, say
   "no equity rounds on record", not "bootstrapped": the record may be incomplete.
6. **M&A** from `ma_deals`: Date | Role (target, buyer, seller) | Counterparty | Value.
7. **Profile facts**: legal name, former names / DBAs, founders, CEO, industry, owners,
   competitors (editorial list) or similar companies.
8. **Footer**: "Source: PrivCo" + profile link + data years, and a line naming any web
   sources or computed figures.

## Comps table

- One row per company: name, HQ state, latest revenue (year, est.), revenue growth 1y / 3y,
  employees, owner, latest valuation (date) or "—", link.
- Put the subject company first, highlighted.
- Above the table say how the set was formed (PrivCo algorithmic peers, criteria matches, or
  the user's own list) and how many rows were left out.
- Medians or averages: compute over reported and estimated values together only if you say so;
  otherwise give both.
- Sort by revenue unless the user asks otherwise.

## Number formatting

- Parse dollar strings; show $1.2B / $340M with one decimal, and keep the currency code when
  it is not USD.
- Growth rates arrive in percent (`"5.0000"` = 5 %).
- Dates from `vc_deals` / `ma_deals` are `{year, month, day}` strings; `day` may be empty, so
  show "Apr 2014" when it is.

## Style (HTML widgets and artifacts)

- Light, plain layout: no gradients, shadows or emoji; sentence case for labels and headers;
  font weights 400 and 500.
- Define colors as CSS variables at the top; inside a chart library use plain hex values in
  mid-range blues and teals.
- Everything visible on load: no tabs or hidden sections. Give charts an `aria-label`.
- Use Chart.js or inline SVG; inline SVG when external scripts are not allowed.
