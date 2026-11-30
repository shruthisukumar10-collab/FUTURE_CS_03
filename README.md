# FUTURE_CS_03: API Security Risk Analysis

**Internship:** Future Interns, Cyber Security Track

**Task:** 3, API Security Risk Analysis

**Author:** Shruthi B

## Overview
This project reviews a public practice API (Restful-Booker) for
common security risks: authentication, authorization, data
exposure, predictable IDs, error handling and security headers.
Findings are explained in simple business language with fixes.

## Contents
- `API_Security_Risk_Analysis_Report.pdf`: the full report
- `screenshots/`: evidence for each test (01 to 06)

## Summary of Findings
| # | Finding | Risk |
|---|---|---|
| 1 | Booking list readable without login | Medium |
| 2 | Booking details readable without login | Medium |
| 3 | Predictable sequential IDs | Medium |
| 4 | Missing security headers | Low |
| 5 | Technology disclosed in headers | Low |

Good controls found: delete blocked without a token (403) and
safe error handling for invalid IDs (404).

## Scope Note
Testing used a public API built for practice. Only a few
non-destructive requests were made. Rate limiting, login and
token handling were not assessed.

## Tools
Hoppscotch, browser developer tools
