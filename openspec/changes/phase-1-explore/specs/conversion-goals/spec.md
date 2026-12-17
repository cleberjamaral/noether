## Purpose

Lets each company define what counts as a conversion, because a trial request, a lead and a purchase are not the same thing.

## ADDED Requirements

### Requirement: Choosing what counts
A person SHALL choose which of the account's Google conversion actions count as their conversion, and give the result a name such as "Trial request". Until they choose, noether SHALL use the actions Google includes in its own conversions figure and say so.

#### Scenario: Hospital company
- **WHEN** the person selects only "30-day trial request" and names it "Trial request"
- **THEN** every conversion figure counts only that action and uses that name

#### Scenario: Changing the choice
- **WHEN** the choice is changed
- **THEN** all periods, including past ones, are recalculated with the new choice

#### Scenario: No conversion actions
- **WHEN** the account has no conversion actions
- **THEN** conversion figures are shown as unavailable, not as zero, with an explanation

### Requirement: Later stage
A person SHALL be able to choose a second set of actions for a later stage, such as "Paying customer", shown next to the main conversion and never added to it.

#### Scenario: Trials and customers
- **WHEN** "Paying customer" is defined as the later stage
- **THEN** screens show trial requests and paying customers as separate figures

### Requirement: Conversion value
When the chosen actions carry a value, noether SHALL show conversion value and value per unit of cost.

#### Scenario: Online shop
- **WHEN** the chosen action is a purchase with a value
- **THEN** conversion value and value divided by cost are shown

#### Scenario: No values
- **WHEN** the chosen actions have no value
- **THEN** value figures are not shown

### Requirement: Recent days still filling in
A person SHALL be able to set how many days usually pass between click and conversion, with 7 as the default. Days newer than that SHALL be marked as still filling in wherever conversions are shown.

#### Scenario: Looking at this week
- **WHEN** a period includes days that are still filling in
- **THEN** those days are marked and the comparison states that conversions may still rise
