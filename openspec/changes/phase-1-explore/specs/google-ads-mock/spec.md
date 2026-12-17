## Purpose

Stands in for Google sign-in and the Google Ads API so that noether can be built and tested without a real account, using generated history with known problems in it.

## ADDED Requirements

### Requirement: Same contract as Google
The mock SHALL use Google's paths, headers, request formats, response formats and error formats. Switching to the real service SHALL require only different addresses and credentials.

#### Scenario: Switching to Google
- **WHEN** noether is configured with Google's addresses and real credentials
- **THEN** no other part of noether needs to change

### Requirement: Emulated sign-in
The mock SHALL offer Google-like sign-in and Ads permission, with one emulated person per company, and SHALL allow refusing either.

#### Scenario: Signing in as the hospital company
- **WHEN** the hospital company's person is chosen on the mock's sign-in page
- **THEN** noether receives that identity and can only reach that person's accounts

### Requirement: Supported requests
The mock SHALL support listing accessible accounts and querying every item the import needs, including paged and streamed results.

#### Scenario: Keyword results by day
- **WHEN** keyword results are requested by date
- **THEN** there is one row per keyword and day with impressions, with cost in millionths of the currency and large whole numbers sent as text

#### Scenario: Unsupported field
- **WHEN** a request asks for something the mock does not support
- **THEN** it is rejected with an error naming it, and no data is invented

### Requirement: Google's limits are imitated
The mock SHALL imitate the known limits that affect noether: changes available for 30 days only, undisclosed search terms, shares reported only as under 10% or over 90%, and budget-lost share available for campaigns but not keywords.

#### Scenario: Old changes
- **WHEN** changes older than 30 days are requested
- **THEN** the request is rejected in Google's error format

### Requirement: Changes are refused and recorded
The mock SHALL record every request it receives, and in this phase SHALL refuse every request that would change an account.

#### Scenario: A change request arrives
- **WHEN** a request to change a campaign, budget or keyword is received
- **THEN** it is refused and appears in the record as an attempted change

### Requirement: Hospital company scenario
The mock SHALL include a company selling an ERP/CRM to hospitals, with 13 months of history, a "30-day trial request" conversion and a later "Paying customer" conversion.

#### Scenario: Planted situation
- **WHEN** the scenario is generated
- **THEN** artificial intelligence keywords start about four weeks before its current date, raise the account's cost clearly and bring almost no trial requests
- **AND** many of their search terms are about general AI tools, not hospital software
- **AND** other keywords bring trial requests steadily, and a profitable campaign is limited by its budget
- **AND** weekends cost money with few trial requests

### Requirement: Online shop scenario
The mock SHALL include an online shop with purchases that carry a value, in a different currency and time zone from the hospital company.

#### Scenario: Both companies in use
- **WHEN** both companies have been imported
- **THEN** each is shown with its own currency, time zone and conversion name

### Requirement: Reproducible history
The same scenario, seed and current date SHALL always generate the same account. Each scenario SHALL list its planted situations for tests only, out of noether's reach.

#### Scenario: Generated twice
- **WHEN** a scenario is generated twice with the same inputs
- **THEN** both accounts are identical

### Requirement: Time can move
The mock's current date SHALL be adjustable. Conversions SHALL belong to the day of the click but appear only after a realistic delay.

#### Scenario: Ten days later
- **WHEN** the current date moves forward ten days
- **THEN** ten new days of results exist
- **AND** earlier days keep their clicks and cost, while their conversions are equal or higher

### Requirement: Failures on demand
The mock SHALL be able to produce expired access, revoked access, missing permission, rate limits, temporary server errors and an interrupted response.

#### Scenario: Rate limit
- **WHEN** the rate limit is switched on and passed
- **THEN** Google's rate-limit error is returned until the limit resets

### Requirement: Verification record
Every imitated behaviour SHALL be listed with the Google Ads API version it imitates and whether it has been checked against official documentation or a real response.

#### Scenario: Before connecting a real account
- **WHEN** someone prepares to connect a real account
- **THEN** they can see which behaviours are still unchecked
