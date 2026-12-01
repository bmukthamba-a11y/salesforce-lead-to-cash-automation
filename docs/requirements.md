# Requirements

## 1. Business Problem
A fictional B2B software company, [Company Name], handles leads manually.
Reps decide for themselves which leads matter, follow-ups get forgotten,
discount approvals happen over email, and nobody is told when a deal closes.

## 2. Goals
- Score and rate every new lead automatically
- Reduce response time for hot leads
- Standardize how opportunities are created
- Require manager approval for large deals
- Automate onboarding steps after a deal is won
- Catch neglected leads and overdue opportunities

## 3. Success Measures
- 100% of new leads receive a score and rating on creation
- Hot leads get a follow-up task within seconds of creation
- No opportunity of $50,000 or more can close without approval
- Closed Won deals always trigger onboarding tasks

## 4. Users
| Role | Needs |
|---|---|
| Sales Rep | Prioritized leads, guided opportunity creation |
| Sales Manager | Approval requests, pipeline visibility |
| Marketing | Confidence that web leads get handled quickly |

## 5. Functional Requirements
| ID | Requirement | Flow |
|---|---|---|
| FR1 | Calculate lead score and rating on create/update | Flow 1 |
| FR2 | Route hot leads to a queue and create a task and email | Flow 2 |
| FR3 | Guide reps through opportunity creation | Flow 3 |
| FR4 | Submit opportunities of $50K+ for approval | Flow 4a |
| FR5 | On Closed Won, update the account and create tasks | Flow 4b |
| FR6 | Daily check for stale leads and overdue opportunities | Flow 5 |

## 6. Assumptions and Constraints
- Built in a Salesforce Developer Edition org (2 licenses, limited storage)
- Declarative only: Flow Builder, no Apex
- Test data is fictional
