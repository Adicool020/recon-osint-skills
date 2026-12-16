---
name: subdomain-enumeration
description: Enumerate subdomains passively first, actively only within program rules.
---

# subdomain-enumeration

## When to use

Use this skill to enumerate subdomains passively first, actively only within program rules. Work only on targets you are authorized to test.

## Steps

1. Query certificate logs, passive DNS, and search indexes.
2. Resolve candidates and group by hosting provider.
3. Flag staging, admin, and legacy names for later review.
4. Respect rate limits and avoid brute force unless rules allow it.

## Evidence to record

Subdomain list with resolution, provider, and priority notes.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
