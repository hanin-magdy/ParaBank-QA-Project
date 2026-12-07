# ParaBank manual testing

ParaBank is Parasoft's public demo banking application, built for testing practice. I used it to run a real set of authentication and account cases and to log what the application actually did.

Everything in this repository was executed on 7 December 2026 against https://parabank.parasoft.com. Every result below is what the application returned, including the failures. The run produced 8 defects, each one logged with steps to reproduce, expected and actual results, severity, and a screenshot.

The cases, the execution and the write-up are my own work. ParaBank is Parasoft's practice application, not a product I have worked on: what I can explain is the testing, the evidence behind each status, and the reasoning behind every severity call.

## What was tested

16 cases in four areas:

- **Registration**: a valid sign-up, the empty form, a missing phone number, password confirmation, letters in the zip code and in the SSN, a username that already exists, and an SSN that already belongs to another customer.
- **Login**: a valid login, a wrong password, a username that does not exist, and empty fields.
- **Account recovery**: the Forgot login info flow with the correct details and with a wrong SSN.
- **Transfer funds and session**: a negative transfer amount, and a protected page opened after signing out.

## Results

| Status | Count |
| --- | --- |
| Pass | 9 |
| Fail | 7 |
| Blocked | 0 |

Seven of the 16 cases failed, and each failure has a defect entry. A case is only marked Pass when I saw the application do what the expected result said.

## Defects

| ID | Defect | Severity | Priority |
| --- | --- | --- | --- |
| D-01 | Zip Code accepts letters and the account is created | Medium | Medium |
| D-02 | SSN accepts letters and the account is created | High | High |
| D-03 | Two customers can register with the same SSN | High | High |
| D-04 | Phone number is the only registration field that is never validated | Low | Low |
| D-05 | Forgot login info cannot find a customer who exists | High | High |
| D-06 | A negative transfer is accepted, and the confirmation claims money moved when it did not | High | High |
| D-07 | A protected page shows an internal error instead of the login page when there is no session | Medium | Medium |
| D-08 | After registering while signed in, the page header keeps the previous customer's name | Medium | Low |

## What this run does not cover

ParaBank is a public demo that other testers use at the same time, so the run stayed on the ordinary functional flows the site is meant for practice on. I did not send injection or script payloads, did not run load or high-volume tests, and did not try to reach another tester's account. Security testing belongs in an environment where that traffic is expected.

The results are from one run on 7 December 2026. ParaBank resets its database from time to time, so a rerun can behave differently.

## Files

- `test-cases.csv` and `Test_Cases_ParaBank.xlsx`: the 16 cases with steps, test data, expected and actual results, status, the linked defect and the evidence file.
- `defect-log.csv`: the 8 defects with steps to reproduce, expected and actual results, severity and priority.
- `TEST_PLAN.md`: scope, environment, approach, test data, entry and exit criteria, and how severity was assigned.
- `evidence/`: one screenshot per case, named after the case ID.

## Test data

Every account in this run was created by me for the purpose. The customer details used are Nour Hassan, 45 Maple Street, Springfield, IL, 62704, phone 2175550143 and SSN 123456789. The phone number uses the 555 range reserved for fiction and the SSN is a placeholder, so no real person's details appear anywhere in this repository.
