# Relevant notes

Notes on gaps between the specs in this repository and the original idea behind
noether, and on places where they may misread it. Read with `docs/roadmap.md` and
`openspec/changes/phase-1-explore`. Last updated 2026-12-17.

Add a comment under "Comments" with the date, the file or section it refers to,
what is missing or misread, and a suggested fix.

## The original idea in short

A PPC management, audit and automation app for small and mid-sized businesses
(agencies later), launched first in Brazil. It combines the strongest parts of
Opteo (one-click improvements, alerts, budget pacing), Adalysis (many account
checks, ad tests, root cause), Optmyzr (rules, spend projection and reallocation)
and Adzooma (account score, opportunities). It follows each customer from the ad to
the closed sale, shows the real return on ad spend, and tests every suggestion in
an in-house audience simulator before money is spent.

## Already in line with the idea

- Google first (Search), Meta later.
- Read-only first, and changes only with the person's approval.
- Each company defines what counts as a conversion, and insights are ranked by it.
- Search terms show when a keyword attracts the wrong audience.
- Mocks follow Google's real contract, so the real API can be swapped in.
- Every prediction is saved, so the simulator can later be judged on real results.

## Gaps

1. **Sales and return on spend come too late.** Following the customer to the
   closed sale is the heart of the idea, but receiving sales from the company's
   systems is under "Later", with its order open. In phase 1, "Paying customer"
   exists only if it is already a Google conversion action, which most small
   companies don't have.
   *Suggestion:* plan sales import (spreadsheet or webhook first, CRMs later) right
   after phase 2, tie each sale to its click, and send it back to Google as an
   offline conversion. Note in the Google facts that offline conversions now go
   through the Data Manager API (to verify).
2. **Audit, alerts and budget pacing are missing from the roadmap.** These are the
   features small companies feel first (Opteo, Adzooma). Budget pacing, meaning
   spend so far and projected spend against the monthly budget, is arithmetic on
   past data like the cost change screen, so it could fit phase 1 without breaking
   "facts only".
   *Suggestion:* add budget pacing to phase 1, and list account checks and alerts
   explicitly in phase 2.
3. **First minutes are thin.** The idea has an Opteo-style setup of about five
   minutes: goal, the conversions that count, protected words (brand and words
   never to pause or add as negatives), and a commercial calendar (Black Friday,
   Mother's Day and others). Phase 1 asks only for the company name and the
   conversion choice.
   *Suggestion:* add protected words and the calendar to `conversion-goals` or a
   new onboarding spec. Phase 2 suggestions and auto mode must respect both.
4. **The external agent (MCP) is not mentioned.** The idea has an MCP server that
   first only reads and later writes only through the same approval queue as the
   app.
   *Suggestion:* add it to the roadmap, at the earliest after phase 1, read-only.
5. **Brazilian market details.** The interface is English, ready for translation,
   which is fine, but the first customers are Brazilian.
   *Suggestion:* make Portuguese (Brazil) the first translation, use BRL in one
   scenario, treat WhatsApp as a conversion channel, and plan for LGPD when customer
   emails and phone numbers are sent back to Google or Meta.
6. **Real accounts earlier.** The roadmap waits for public launch to use real data.
   Google's Explorer access lets a developer token read real accounts of a few
   pilot customers, with a daily operations limit, before Basic or Standard access.
   *Suggestion:* request the token during phase 1 and test with one real pilot
   account. Check the current limits in Google's documentation.

## Possible misreadings

- **"Persona panel" in phase 3.** In the idea, this is noether's own rule-based
  simulator, with no link to the separate Persona product: no shared code, data
  or service, and no LLM or trained model inside it. If phase 3 means something
  else, say so in the roadmap.
- **Two simulations or one.** Phase 2 has "simulation from history" and phase 3 has
  the panel. The idea has one engine: personas fitted to the account's history,
  paired runs with and without the change using the same random draws, and a
  verdict of ship, don't ship or unclear, with an interval.
  *Suggestion:* build phase 2's simulation as the first version of that engine,
  so it is not written twice.
- **"Unclear" is a valid answer.** With little history the interval is wide, and
  noether should say so instead of forcing a recommendation.
- **Recovering a hidden audience is not proof.** It shows the fitting works inside
  the simulator's own model, not that the model describes real buyers. Real
  accuracy comes only from comparing saved predictions with live results.
- **A run with no change must match exactly.** Identical output, from shared random
  draws and deterministic replay, not "close enough".
- **Auto mode versus approval.** The idea says nothing changes in an ad account
  without the person's approval, and rules send their changes to an approval queue.
  Roadmap level 3 lets noether edit by itself. If that is a deliberate change, keep
  it, but state it, and keep the spending limit, the off switch, protected words and
  undo for every change.
- **Search only and the online shop.** Online shops usually spend most on
  Performance Max and Shopping, not Search. The shop scenario is fine for testing
  currency and purchase values, but should not be read as a typical shop account.
- **Keywords before the auction layer.** Until the simulator models auctions and
  quality, keyword changes have no auction effects inside it. Its verdicts on bids
  and keywords should say so.
- **Compute cost.** Many personas over a simulated year, run twice for each
  suggestion, is heavy. Keep state compact and run simulations in the job queue,
  never inside a page request.

## Open decisions

- Name and price.
- Which CRMs to support first.
- Whether auto mode (roadmap level 3) replaces approval or only runs inside it.

## Comments

<!-- YYYY-MM-DD · file or section · what is missing or misread · suggested fix -->
