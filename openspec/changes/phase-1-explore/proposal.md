# Proposal: Phase 1, Explore

## Why

Companies paying for Google Search ads often see costs rise without knowing why.
Before noether can advise them or change anything, it must show their own data in
a way they can trust. Phase 1 delivers that, read-only, and lays the foundation
that later phases build on.

## What Changes

- A person signs in with Google and gets a private space for their company.
- They connect one Google Ads account. noether reads from it and never changes it.
- noether imports 13 months of history and refreshes it daily.
- They choose which Google conversion actions count as a conversion for them.
- They explore the results: overview, what drove a cost change, campaigns,
  keywords, search terms, timing, and recent account changes.
- A mock of Google (sign-in and Ads) stands in for the real one, with two
  emulated companies: an ERP/CRM for hospitals and an online shop.

**Done when** someone signed in as the hospital company can find, using only
phase 1 screens, that the artificial intelligence keywords raised their cost
without bringing trial requests, and which searches those keywords attracted.

## Capabilities

### New Capabilities
- `company-access`: Google sign-in, and separation between companies.
- `google-ads-connection`: connecting an account, the read-only guarantee, disconnecting.
- `account-import`: importing history, keeping it fresh, and proving it is complete.
- `conversion-goals`: what counts as a conversion for each company.
- `explore-dashboard`: the screens and how their numbers are calculated.
- `google-ads-mock`: stand-in Google services with generated account history.

### Modified Capabilities
None.

## Out of scope

- Insights, recommendations, simulation and predictions (phase 2).
- Any change to a Google Ads account (phase 2). Auto mode comes later still.
- Personas (phase 3). Meta, competitors and receiving sales from other systems (later).
- Subscription billing, inviting colleagues, and several Ads accounts per company.
- Campaign types other than Search. Their total cost is shown so nothing is hidden.

## Assumptions to confirm

1. One person and one Google Ads account per company is enough for phase 1.
2. 13 months of history is enough. It allows comparing a month with a year earlier.
3. "What drove a cost change" belongs here. It is arithmetic on past data, not
   advice, and it answers the hospital company's main question.
4. Google's behaviour is described from memory. Each item is checked against the
   official documentation before a real account is connected.

## Impact

- First code in the project: one TypeScript application with a Postgres database.
- Phase 1 on mocks proves the product works. It does not prove it works with
  Google until a Google test account, and then a real account, is connected.
- Launching publicly needs a Google Ads developer token and Google's app
  verification. Both take time and should be requested during phase 1.
