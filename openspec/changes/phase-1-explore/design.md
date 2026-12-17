# Design: Phase 1, Explore

## Context

New project. TypeScript with Postgres, one application, no separate back end
(decided by the user). Development happens without access to Google, so every
Google service must be replaceable by a local one. See proposal.md for why.

## Goals / Non-Goals

**Goals:**
- Figures that always add up and can be traced to what Google returned.
- A structure where phase 2 adds writing without loosening phase 1's guarantee.

**Non-Goals:**
- A general connector for several ad platforms. Meta has no keywords, so a shared
  model made now would be a guess.
- Choosing the hosting provider. Nothing here may depend on one.

## Decisions

### 1. One codebase, three processes
- **web**: Next.js, screens and server code.
- **worker**: imports, using `pg-boss`, a job queue stored in Postgres.
- **google-mock**: a small HTTP server, for development and tests only.

Imports take minutes and must survive a closed page, so they cannot run inside
web requests. *Alternative:* Redis with a queue library. Rejected: another service
to run, for no benefit at this size.

### 2. The mock is a real HTTP server
noether calls Google's REST interface with plain requests, and the address comes
from configuration. *Alternative:* replacing functions inside the code during
tests. Rejected: it would not exercise addresses, headers, paging, streaming or
errors, which is where real connections break. *Alternative:* an unofficial Google
Ads library. Rejected: it is harder to point at a mock and hides what is sent.

### 3. One gateway to Google Ads, with an allowed list
All Google Ads traffic passes through one module that accepts only three requests:
list accessible accounts, `search` and `searchStream`. Everything else is blocked
and logged. No other module may call Google's address, enforced by a lint rule and
a test. Phase 2 will add a separate writing gateway that checks the connection's
access level, leaving this one unchanged.

### 4. Two separate Google permissions
Sign-in asks for identity only. Google Ads access is a second request. Both use
`openid-client`. Sessions are random values stored hashed in Postgres, sent in a
secure cookie. Google Ads tokens are encrypted (AES-256-GCM) with a key supplied by
the environment, never stored in the database.

### 5. Company separation enforced twice
Every table holding company data has a `company_id`. Queries go through a helper
that sets the company for the transaction, and Postgres row-level security refuses
other rows. One forgotten filter then returns nothing instead of another
company's data. The application's database user cannot bypass these rules.

### 6. Store facts as Google gives them, calculate on reading
One table per level of detail, one row per day:

| Table | One row per |
|---|---|
| `campaign_day`, `campaign_hour` | campaign and day, or day and hour |
| `ad_group_day`, `keyword_day` | ad group or keyword, and day |
| `search_term_day` | search term, matching keyword and day |
| `conversion_day` | item, conversion action and day |
| `account_change` | change |
| `entity_version` | item and version of its settings (budget, bid, status...) |

- Money is stored as whole millionths, never as decimals.
- Conversions are stored per action because Google can credit fractions of a
  conversion, and because the company may change which actions count.
- Conversion rates, costs per conversion and shares are never stored. They are
  calculated from sums, in one shared module used by all screens.
- Tables are partitioned by month only if measurements require it.

### 7. Cost change calculation
For an item with clicks C and average price P in periods 0 and 1:
- from clicks: `(C1 - C0) × (P0 + P1) / 2`
- from price: `(P1 - P0) × (C0 + C1) / 2`

These two add up exactly to the cost change. Items with clicks in only one period
are "newly active" or "stopped", because no price exists to compare. The total is
the sum over keywords plus the remainder not linked to keywords. Calculating per
item and adding up avoids blaming "price" when the cause is a different mix of
keywords.

### 8. Shares weighted by opportunity
Daily impression share is combined as `sum(impressions) / sum(impressions / share)`.
Other shares are weighted by the same available impressions. "Under 10%" and "over
90%" are stored with a flag so approximate results can be marked.

### 9. Imports in small repeatable steps
An import is split into steps of one level of detail and one month. Each step
replaces its dates in one transaction, so repeating it is harmless. Refreshes
re-read the longest click-to-conversion window among the account's conversion
actions, at most 90 days. A lock allows one import per account.

### 10. Generated history comes from a small model of demand
Each scenario defines demand per keyword, weekday and hour, price per click,
interest of the searcher, and chance and delay of conversion. Search terms and
keywords are generated first and added up, so totals always agree. The model lives
in the mock's folder, and the application may not import from it. Phase 2 will let
the same model react to changes.

### 11. Interface
`next-intl` for texts from the first screen. `recharts` for charts. Filters and
period live in the page address. Test tools: `vitest`, and `playwright` with the
browser already installed.

## Risks / Trade-offs

- [The mock differs from Google, because it is written from memory] → Verification
  record; check against a Google test account before any real one. Test accounts
  have no results, so results can only be checked with a real account.
- [Generated data is too clean and hides problems] → Include gaps, undisclosed
  searches, late and fractional conversions, and days without results.
- [Good screens for two invented companies may not suit real ones] → Show phase 1
  to a real company before finishing phase 2.
- [People hesitate at Google's "manage your campaigns" text] → Explain before
  Google's screen. Alternative for later: being invited as a read-only user.
- [Search terms become a very large table] → Measure with the large generated
  account before optimising.
- [Google may require specific features from tools like this, especially once they
  make changes] → Read its tool policy before phase 2 is specified.

## Open Questions

- Hosting provider and region. Any place that runs Node.js and Postgres works.
- Who maintains noether, which affects how much operational documentation is needed.
