## Purpose

Lets a person sign in with Google and work in a space that belongs only to their company.

## ADDED Requirements

### Requirement: Sign in with Google
People SHALL sign in with their Google account. Signing in SHALL request only their identity, never access to Google Ads.

#### Scenario: First sign-in
- **WHEN** someone signs in for the first time
- **THEN** they are asked for their company's name and a space is created for it
- **AND** they are taken to the step that connects Google Ads

#### Scenario: Returning
- **WHEN** someone who already has a company signs in
- **THEN** they arrive at their company's overview

#### Scenario: Sign-in cancelled
- **WHEN** someone cancels on Google's screen
- **THEN** they return to the sign-in page with a message and no account is created

### Requirement: Signing out
People SHALL be able to sign out, and a signed-out session MUST NOT be usable again.

#### Scenario: Old session reused
- **WHEN** a request uses a session that was signed out or has expired
- **THEN** no company data is returned and the person is sent to sign in

### Requirement: Companies are separated
A person SHALL only be able to see data belonging to their own company.

#### Scenario: Asking for another company's data
- **WHEN** someone requests an address or identifier that belongs to another company
- **THEN** the answer is the same as for something that does not exist

### Requirement: Ready for translation
The interface SHALL be in English, with every text translatable without changing screens. Dates and numbers SHALL follow the chosen language, and money SHALL use the Google Ads account's currency.

#### Scenario: Adding a language
- **WHEN** a complete set of translated texts is added for another language
- **THEN** every screen can be shown in it, with its date and number formats
