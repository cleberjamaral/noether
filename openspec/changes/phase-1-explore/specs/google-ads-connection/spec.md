## Purpose

Connects a company's Google Ads account with a guarantee that noether only reads from it in this phase.

## ADDED Requirements

### Requirement: Connecting an account
A person SHALL be able to grant access to Google Ads and choose one account to connect. This permission SHALL be requested separately from sign-in.

#### Scenario: Choosing an account
- **WHEN** access is granted and Google returns several accounts
- **THEN** they are listed by name and number, and the person chooses one
- **AND** manager accounts are shown as not selectable, with the reason

#### Scenario: No usable account
- **WHEN** access is granted but there is no account that can be connected
- **THEN** the person is told so and can try another Google login

#### Scenario: Permission refused
- **WHEN** the person refuses the permission
- **THEN** nothing is connected and they can try again

### Requirement: Honest permission request
Before sending someone to Google, noether SHALL explain that Google's screen mentions managing campaigns because Google has no read-only option, and that noether only reads in this version.

#### Scenario: Before granting access
- **WHEN** someone chooses to connect Google Ads
- **THEN** the explanation is shown before Google's screen

### Requirement: Read-only guarantee
noether SHALL send only requests that read data to Google Ads. Any other request MUST be blocked inside noether before it is sent.

#### Scenario: A change is attempted
- **WHEN** any part of noether tries to send a request that could change an account
- **THEN** it is blocked and recorded as an error, and Google receives nothing

#### Scenario: Checking a complete use of the product
- **WHEN** every phase 1 feature has been used against the mock
- **THEN** the mock's request record contains no attempt to change the account

### Requirement: Access level per connection
Each connection SHALL record an access level, and in this phase the only level is read-only. A later version MUST NOT raise the level of an existing connection without the person's explicit approval.

#### Scenario: Viewing the connection
- **WHEN** someone opens the connection settings
- **THEN** they see the account's name, number, access level and last import

### Requirement: Access lost
When Google no longer accepts the connection, noether SHALL say so, keep showing data already imported with its date, and offer to reconnect.

#### Scenario: Access revoked at Google
- **WHEN** an import fails because access was revoked or expired
- **THEN** every screen shows that data is no longer being updated, since when, and how to reconnect

### Requirement: Disconnecting
A person SHALL be able to disconnect the account and choose whether to delete its imported data.

#### Scenario: Disconnect and keep data
- **WHEN** someone disconnects and keeps the data
- **THEN** the stored access is deleted, revoked at Google, and imports stop
- **AND** the data stays visible, marked as no longer updated

#### Scenario: Disconnect and delete data
- **WHEN** someone disconnects, chooses deletion and confirms
- **THEN** the access and all data imported from that account are deleted

### Requirement: Access is protected
Stored Google access SHALL be encrypted, and MUST NOT appear in screens, logs or error messages.

#### Scenario: A failing request is logged
- **WHEN** a request to Google fails and is logged
- **THEN** the log contains no token or secret
