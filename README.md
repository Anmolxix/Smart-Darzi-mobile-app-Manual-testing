# Smart Darzi — Manual QA Testing Project

Manual QA test plan, execution, and bug report for the **Smart Darzi** mobile application (client: Cloud Sathi), covering registration, login, profile management, tailor browsing, order history, and body measurement flows across Android and iOS.

## Summary

| Metric | Count |
|---|---|
| Test Scenarios | 7 |
| Total Test Cases | 28 |
| Passed | 22 |
| Failed | 5 |
| Blocked | 1 |
| Bugs Found | 4 |

## Test Environment

| Item | Details |
|---|---|
| Android Device | Xiaomi Redmi Note 9 Pro (Android 12) |
| iOS Device | iPhone 15 (iOS 26.5) |
| Testing Types | Functional, UI/UX, Cross-Platform, Black-Box, Boundary Value Analysis, Edge Case, End-to-End |

## Key Bugs Found

| ID | Description | Severity | Priority |
|---|---|---|---|
| BUG_R_101 | OTP verification page crashes during registration — account is saved to the database but becomes permanently unverifiable | Critical | P0/P1 |
| BUG_L_101 | Unverified account causes the same OTP crash on login, permanently locking the user out with no recovery path | High | P0 |
| BUG_O_101 | Order search returns no results even when a matching order exists (search indexing issue) | Medium | P1 |
| BUG_L_102 | "Forgot password" accepts an unregistered email and redirects to OTP instead of showing an error | Low | P2 |

The registration/login crash (BUG_R_101 → BUG_L_101) was the most significant finding: it's a **critical, un-recoverable lockout bug** — a user who hits the OTP crash during signup can never verify or log in again, since the account already exists in the database but the only path to verify it also crashes.

## Scope

**In scope:** registration & login, onboarding, profile setup/editing, body measurement entry, tailor browsing & adding, order history/status, form validation, cross-platform behavior (Android vs iOS).

**Out of scope:** actual order placement, payment gateway, tailor-side app, backend/server performance, third-party API internals.

**Planned but not executed:** QR code scanner (no active tailor QR codes available in the test location at the time of testing).

## Repository Structure

```
smart-darzi-qa-testing/
├── README.md
├── docs/
│   ├── Test-Plan-Smart-Darzi.pdf       # Objectives, scope, environment, schedule, risks
│   └── Test-Report-Smart-Darzi.pdf     # Full test case log (28 cases) + bug report
└── screenshots/
    ├── ios-otp-crash.png               # BUG_R_101 / BUG_L_101 evidence
    ├── android-bug-forgot-password.jpeg # BUG_L_102 evidence
    ├── order-search-no-results.png     # BUG_O_101 evidence
    └── order-search-bug-detail.png     # BUG_O_101 evidence
```

## Methodology

Testing followed a standard black-box QA process: test plan → scenario/test case design (28 cases across 7 scenarios) → manual execution on real Android and iOS devices → bug logging with severity/priority classification and reproduction steps → summary reporting. Each test case includes prerequisites, steps, test data, expected vs. actual result, and a pass/fail outcome.

## Author

Anmol Dahal
