# Test plan: ParaBank authentication and account services

## Objective

Run the registration, login, account recovery, transfer and session cases against a real application and record what it actually does, including the defects. ParaBank is a live public demo, so every result in this repository comes from the running application on 7 December 2026, not from a description of how it should behave.

## Scope

In scope:

- Registration: required field validation, format validation, password confirmation, duplicate username, duplicate SSN, and registering while another customer is signed in.
- Login: valid login, wrong password, unknown username, and empty credentials.
- Account recovery: the Forgot login info flow.
- Transfer funds: a negative amount between two accounts of the same customer.
- Session: a protected page opened after signing out.

Out of scope for this run:

- Bill Pay, Request Loan, Find Transactions and Update Contact Info.
- Cross-customer data access and authorisation checks between accounts.
- Performance, accessibility and cross-browser checks.
- Automated regression. This run is manual.
- Security testing. ParaBank is a public demo shared with other testers, so no injection or script payloads were sent, no load or high-volume tests were run, and nothing was attempted against another tester's account. That kind of testing needs an environment where it is expected.

## Environment

- Application: ParaBank, https://parabank.parasoft.com/parabank
- Browser: Chrome, desktop viewport
- Date of execution: 7 December 2026
- Accounts: created during the run, customer details Nour Hassan, 45 Maple Street, Springfield, IL, 62704

## Approach

Each case was written first with the expected result, then run against the live application. The actual result was copied from the page, with a screenshot saved as evidence. Where a field value mattered, the value was read back from the page before submitting so a failure could not be blamed on a mistyped field. The Forgot login info case is the one that needed this: the lookup failed, and the field values were checked before accepting that as a defect.

A case is marked:

- **Pass** when the application did what the expected result said.
- **Fail** when it did something else, with the difference recorded and a defect raised.
- **Blocked** when the case could not be run or the application never received the request. A blocked case is not a pass.

## Test data

| Field | Value |
| --- | --- |
| First name | Nour |
| Last name | Hassan |
| Address | 45 Maple Street |
| City | Springfield |
| State | IL |
| Zip code | 62704 |
| Phone | 2175550143 |
| SSN | 123456789 |
| Password | Test@12345 |

Invalid variants were used deliberately in the negative cases: zip code ABCDE, SSN ABC-DEF, mismatched confirmation password, an existing username, an existing SSN, and a negative transfer amount. The phone number uses the 555 range reserved for fiction, and every account was created by me during the run.

## Entry and exit criteria

Entry: the application loads, the registration and login pages respond, and a test account can be created.

Exit: all planned cases have a recorded status. Every failure has a defect with steps, evidence and a severity. Any case that could not be run is recorded as Blocked with the reason.

## Severity and priority

Severity is how much damage the defect does to the customer or the business. Priority is how soon it should be fixed.

- **High severity**: the customer's money, identity or access is affected, or a flow the customer depends on does not work at all.
- **Medium severity**: the application accepts input it should reject, or shows the customer the wrong information, without direct loss.
- **Low severity**: a gap in validation or a display problem that does not block the customer.

## Deliverables

- `test-cases.csv` and `Test_Cases_ParaBank.xlsx`: the executed cases.
- `defect-log.csv`: the defects found.
- `evidence/`: one screenshot per case.
