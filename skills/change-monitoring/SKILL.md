---
name: change-monitoring
description: Detect new assets, endpoints, and releases worth retesting.
---

# change-monitoring

## When to use

Use this skill to detect new assets, endpoints, and releases worth retesting. Work only on targets you are authorized to test.

## Steps

1. Snapshot asset and endpoint lists with dates.
2. Diff on a schedule and review only what changed.
3. Prioritize new auth, payment, and upload surfaces.
4. Log false positives so the diff stays useful.

## Evidence to record

Diff reports, prioritized changes, and retest outcomes.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
