# Tasks: Phase 1, Explore

Each group ends with something that can be shown. Tests belong to the task they check.

## 1. Foundation

- [ ] 1.1 Create the TypeScript application with web, worker and google-mock processes; verify one command starts all three and each answers a health check
- [ ] 1.2 Set up local Postgres, migrations and a restricted application database user; verify migrations run on an empty database and that user cannot bypass row-level security
- [ ] 1.3 Set up unit tests, browser tests, type checks and lint; verify one command runs them all
- [ ] 1.4 Add the translation setup with English and a test-only second language; verify a test fails when a screen contains untranslated text
- [ ] 1.5 Write a README for setup and running; verify its commands work from a clean copy

## 2. Google mock (deliverable: a browsable fake account)

- [ ] 2.1 Build sign-in and Ads permission pages with both emulated people; verify tests cover accepting, refusing and revoking
- [ ] 2.2 Build the demand model and history generator; verify the same inputs give identical accounts and all levels add up
- [ ] 2.3 Create the hospital scenario; verify a test for every planted situation
- [ ] 2.4 Create the online shop scenario with another currency and time zone; verify purchase values are present
- [ ] 2.5 Implement account listing, `search` and `searchStream` for the needed queries; verify response formats, paging and rejection of unsupported fields
- [ ] 2.6 Imitate Google's limits: 30-day changes, undisclosed searches, imprecise shares; verify one test for each
- [ ] 2.7 Add movable time and late conversions; verify moving ten days keeps clicks and cost and never lowers conversions
- [ ] 2.8 Add failures on demand, the request record and refusal of changes; verify each failure uses Google's error format
- [ ] 2.9 Write the verification record; verify a test fails when a supported request is missing from it

## 3. Sign-in and company space

- [ ] 3.1 Implement sign-in, cancelling, sessions and sign-out; verify a signed-out session is refused
- [ ] 3.2 Implement company creation at first sign-in; verify returning people reach their overview
- [ ] 3.3 Enforce company separation in the database and the application; verify that every address returns "not found" for the other company's items

## 4. Connecting Google Ads

- [ ] 4.1 Build the read-only gateway with its allowed list; verify every known change request is blocked before sending, and the lint rule catches direct calls
- [ ] 4.2 Build the explanation, permission and account choice, including manager and no-account cases; verify with browser tests
- [ ] 4.3 Encrypt stored access and remove secrets from logs; verify a failing request leaves no token in logs or the database
- [ ] 4.4 Build connection settings with access level, reconnecting, and both ways of disconnecting; verify deletion leaves no imported rows

## 5. Import

- [ ] 5.1 Create the fact and settings tables; verify money and fractional conversions are stored without loss
- [ ] 5.2 Implement the first import in monthly steps with progress; verify it completes for both companies and survives stopping the worker midway
- [ ] 5.3 Implement daily and requested refresh with re-reading and locking; verify a late conversion appears on its click day and no double refresh runs
- [ ] 5.4 Implement waiting and retrying after limits and errors; verify against each mock failure
- [ ] 5.5 Implement the completeness check; verify a deliberately removed day is detected and shown
- [ ] 5.6 Keep changes and settings after Google drops them; verify by moving the mock's time forward 60 days

## 6. Conversions and calculations

- [ ] 6.1 Build the shared calculation module: totals, rates, weighted shares, comparisons; verify with hand-calculated examples, including zero conversions and missing periods
- [ ] 6.2 Implement the cost change calculation; verify for randomly generated accounts that parts always add up exactly
- [ ] 6.3 Build conversion settings: main, later stage, name and usual delay; verify changing them recalculates past periods

## 7. Screens (deliverable: phase 1 complete)

- [ ] 7.1 Build the shared frame: navigation, period choice, data date, mock label and missing-access notice; verify the period survives moving between screens
- [ ] 7.2 Build the overview with chart, change marks and filling-in days; verify figures equal the mock's totals
- [ ] 7.3 Build the cost change screen by campaign and keyword; verify the artificial intelligence keywords appear as newly active
- [ ] 7.4 Build the campaigns and keywords screens with search, sort and filters; verify with browser tests
- [ ] 7.5 Build the search terms screen, including undisclosed searches; verify it adds up to the keyword's total
- [ ] 7.6 Build the timing and account changes screens; verify weekday averages in an uneven period
- [ ] 7.7 Check keyboard use, phone width and meaning without colour on every screen; verify with automated accessibility checks and screenshots

## 8. Whole-product checks

- [ ] 8.1 Run the hospital company's story from sign-in to explanation in a browser; verify the proposal's "Done when" statement
- [ ] 8.2 Run every feature and read the mock's record; verify there was no attempted change
- [ ] 8.3 Generate an account with 50 campaigns, 5,000 keywords and 13 months; verify every results screen shows figures within 2 seconds
- [ ] 8.4 Check that the same item and period shows the same figure on every screen; verify with an automated comparison
