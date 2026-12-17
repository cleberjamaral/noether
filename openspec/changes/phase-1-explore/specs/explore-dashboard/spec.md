## Purpose

Shows a company its own Google Search results from several perspectives, so that it can see where money goes and what it brings, without giving advice.

## ADDED Requirements

### Requirement: Period and comparison
Every results screen SHALL use a chosen period and compare it with another. The default SHALL be the last 30 complete days against the 30 before. The choice SHALL stay the same when moving between screens and be part of the page's address.

#### Scenario: Same period a year earlier
- **WHEN** the person compares with the same period a year earlier
- **THEN** all figures and changes use those dates, in the account's time zone

#### Scenario: Comparison without data
- **WHEN** the comparison period has no imported data
- **THEN** changes are shown as unavailable, not as growth from zero

### Requirement: Overview
The overview SHALL show cost, impressions, clicks, average cost per click, conversions, conversion rate and cost per conversion, each with its change, and their daily development.

#### Scenario: No conversions
- **WHEN** there is cost but no conversions
- **THEN** cost per conversion is shown as not available, never as zero

#### Scenario: Other campaign types
- **WHEN** the account also spent money outside Search campaigns
- **THEN** that cost is shown separately as not analysed by noether

### Requirement: What drove the cost change
noether SHALL split the change in cost between two periods into more or fewer clicks, a higher or lower price per click, newly active items and items that stopped. It SHALL do this by campaign and by keyword, with each item's change in conversions beside it.

#### Scenario: The parts add up
- **WHEN** a cost change is explained
- **THEN** the parts add up exactly to the total change in cost

#### Scenario: New keywords raise the cost
- **WHEN** keywords with no cost in the comparison period spent money in the current one
- **THEN** they are grouped as newly active, with their cost and conversions

#### Scenario: Cost without keywords
- **WHEN** part of a campaign's cost is not linked to any keyword
- **THEN** that part is shown separately, so that keywords and remainder add up to the campaign

### Requirement: Campaigns
The campaign screen SHALL show each Search campaign's status, daily budget, bidding method, results, impression share, top and absolute-top impression share, and share lost to budget and to rank.

#### Scenario: Shares over several days
- **WHEN** shares are shown for a period of several days
- **THEN** they are weighted by the impressions available each day, not averaged

#### Scenario: Values Google does not state exactly
- **WHEN** Google reports only that a share is below 10% or above 90%
- **THEN** it is shown as "under 10%" or "over 90%", and a period that includes it is marked as approximate

### Requirement: Keywords
The keyword screen SHALL show each keyword's match type, status, bid, quality score, first active date, position figures and results. It SHALL allow searching, sorting and filtering by campaign, ad group, status and results.

#### Scenario: Money without conversions
- **WHEN** the person filters keywords with cost and no conversions in the period
- **THEN** only those are listed, with their total cost

#### Scenario: Automated bidding
- **WHEN** a keyword's campaign uses automated bidding
- **THEN** its bid is shown as set by Google, not as an amount the company controls

### Requirement: Search terms
The search term screen SHALL show what people typed, the keyword that matched it and the results, and SHALL allow opening the search terms of one keyword.

#### Scenario: Checking the intention behind a keyword
- **WHEN** the person opens the search terms of an artificial intelligence keyword
- **THEN** the searches that triggered it are listed with their clicks, cost and conversions

#### Scenario: Searches Google does not disclose
- **WHEN** search terms add up to less than the keyword or campaign total
- **THEN** the difference is shown as searches not disclosed by Google

### Requirement: Timing
The timing screen SHALL show results by day of the week and by hour of the day, in the account's time zone.

#### Scenario: Fair comparison of weekdays
- **WHEN** a period contains five Mondays and four Tuesdays
- **THEN** weekdays are compared by their average per day as well as their total

### Requirement: Account changes
noether SHALL list imported account changes with their date, author, item, and the value before and after, and mark their dates on the overview's chart.

#### Scenario: Before the first import's reach
- **WHEN** the period starts before the earliest change Google could provide
- **THEN** the screen states from which date changes are known

### Requirement: Facts only
Phase 1 screens SHALL describe what happened and MUST NOT recommend actions, predict results, or state why people behaved as they did.

#### Scenario: A keyword with poor results
- **WHEN** a keyword has cost and no conversions
- **THEN** its figures are shown without advice to pause, remove or change it

### Requirement: Every figure can be trusted
Each results screen SHALL show when the data was last updated, explain how each calculated figure is obtained, and show the same figure for the same item and period on every screen.

#### Scenario: Same campaign, two screens
- **WHEN** a campaign's cost is read on two screens for the same period
- **THEN** both show the same amount

### Requirement: Usable and fast
Screens SHALL work with a keyboard, on desktop and phone widths, and MUST NOT use colour as the only way to convey meaning. With 50 campaigns, 5,000 keywords and 13 months of data, each results screen SHALL show its figures within 2 seconds.

#### Scenario: Large account
- **WHEN** the keyword screen is opened for an account of that size
- **THEN** its first page of figures appears within 2 seconds

### Requirement: Mock data is labelled
When a company's data comes from a mock account, every screen SHALL say so.

#### Scenario: Viewing the hospital company
- **WHEN** someone views the emulated hospital company
- **THEN** a label on every screen states that the data is generated
