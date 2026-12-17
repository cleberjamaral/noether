# noether: decisions and roadmap

Notes behind the specs in `openspec/`. Last updated 2026-12-17.

## Decided
**Product**
- Subscription SaaS used by many companies.
- Users sign in with their Google account.
- Google Ads only (Search) for the MVP. Meta comes later.
- Full-stack TypeScript with Postgres, front and back in one application.

**Data**
- No real account exists. We build on mocks of Google's endpoints and on
  historical data we generate ourselves.
- We emulate the first user: a company selling an ERP/CRM to hospitals.
  Second example: an online shop.

**Conversions**
- Each company defines what counts as a conversion (trial request, lead,
  purchase...). "Better results" means more of what that company defined, for
  its money. Insights are ranked by it.

**Changes: three levels of trust**
1. noether only reads (phase 1).
2. People edit their Google Ads settings through noether, optionally starting
   from a suggestion (phase 2). Includes keywords, campaign budgets, and bids by
   weekday where Google allows it.
3. Auto mode: noether edits by itself, using parameters the user defines. It
   arrives after the closed loop. Settings are JSON, checked before saving, keep
   every version, and always include a spending limit and an off switch.

Google treats all three as one permission, so noether enforces the levels and
asks the user before moving up. Every prediction is saved for later comparison.

**Interface**
- English, ready for translation. Each account's own currency.

## Phases
| Phase | Deliverable | Status |
|---|---|---|
| 1. Explore | Read-only view of Google Ads data | spec written: `openspec/changes/phase-1-explore`, awaiting review |
| 2. Insights and adjustments | Insights and simulation from history, changes made by the user. Search terms show when a keyword attracts the wrong audience | agreed |
| 3. Persona panel | Suggestions tested against personas, then applied | agreed, designed in a later conversation |
| Later | Closed loop that tunes the panel, then auto mode. Also conversions from the company's systems, Meta, and competitors | order of the rest open |

## Reference case: hospital ERP/CRM
- Conversion: a click that became an account requesting the 30-day free trial.
- Someone added keywords such as "artificial intelligence for hospitals".
- Costs went up and results did not follow.
- General AI companies such as ChatGPT appear as competitors, although they are
  in a different market.
- noether should explain why this happened and what to change.

## Google facts that affect the design (from memory, to verify)
- Budgets belong to campaigns, not keywords. Keywords have bids, and those only
  matter where the campaign does not use automated bidding.
- Google has one Ads permission covering both reading and changing. There is no
  read-only version, so noether itself must guarantee phase 1 is read-only.
- That permission needs Google's app verification before public launch.
- Test accounts accept connections and changes but never show ads, so they have
  no clicks, costs or conversions.
- Competitor domains come from Auction Insights, which has restricted API access.

## Open
1. Hosting, deadline, and who maintains it.
2. Order of conversions from other systems, Meta and competitors.
3. The assumptions listed in the phase 1 proposal.
