## Purpose

Brings a Google Ads account's history into noether, keeps it fresh, and shows whether it can be trusted.

## ADDED Requirements

### Requirement: Imported data
noether SHALL import the last 13 months, by day, for Search campaigns, ad groups, keywords and search terms, plus results by hour for campaigns. It SHALL also import budgets, bids, bidding method, match types, negative keywords, quality scores, conversion actions and the account's recent changes.

#### Scenario: Newer account
- **WHEN** the account has less than 13 months of history
- **THEN** everything available is imported and screens state the first date with data

### Requirement: First import
The first import SHALL start when an account is connected, run in the background and show its progress.

#### Scenario: Leaving during the import
- **WHEN** the person closes the page during the first import
- **THEN** the import continues and its progress is correct when they return

#### Scenario: Interrupted import
- **WHEN** an import is interrupted
- **THEN** it continues from where it stopped, without missing or duplicated days

### Requirement: Staying fresh
noether SHALL refresh the data daily and on request. Each refresh SHALL re-read recent days for as long as conversions can still be added to them, according to the account's own conversion settings.

#### Scenario: A late conversion
- **WHEN** a conversion is reported today for a click made 12 days ago
- **THEN** after the next refresh it appears on the day of the click

#### Scenario: Two refreshes at once
- **WHEN** a refresh is requested while another is running for the same account
- **THEN** no second refresh starts and the running one is shown

### Requirement: Keeping what Google forgets
Google provides account changes for only the last 30 days. noether SHALL keep the changes and settings it has imported after Google stops providing them.

#### Scenario: An older change
- **WHEN** a change was imported 60 days ago
- **THEN** it is still visible in noether

### Requirement: Completeness check
After each import noether SHALL compare its totals for impressions, clicks, cost and conversions with the totals Google reports for the same account and dates.

#### Scenario: Totals do not match
- **WHEN** imported campaign totals differ from Google's
- **THEN** the affected dates are shown as possibly incomplete, with the difference

### Requirement: Failures do not mislead
noether SHALL retry temporary failures and rate limits automatically. Partly imported data MUST NOT be shown as complete.

#### Scenario: Rate limit reached
- **WHEN** Google refuses requests because a limit was reached
- **THEN** the import waits and continues later, and the last complete data stays visible with its date
