---
name: github-dorking-safety
description: Search public code for leaked references without touching secrets.
---

# github-dorking-safety

## When to use

Use this skill to search public code for leaked references without touching secrets. Work only on targets you are authorized to test.

## Steps

1. Search for the target domain, app names, and config file names.
2. Record findings by location and type, never copy secret values.
3. Distinguish test fixtures and examples from real credentials.
4. Report exposure paths so owners can rotate, without using found secrets.

## Evidence to record

Search queries used, locations found, and secret type without values.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
