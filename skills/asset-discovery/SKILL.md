---
name: asset-discovery
description: Build an in-scope asset list from public sources before testing anything.
---

# asset-discovery

## When to use

Use this skill to build an in-scope asset list from public sources before testing anything. Work only on targets you are authorized to test.

## Steps

1. Start from the program scope and list root domains and ranges.
2. Collect subdomains, IPs, and hosted services from passive sources.
3. Mark each asset in scope, out of scope, or unknown; unknown stays untouched.
4. Record source and date for every asset so the list can be refreshed.

## Evidence to record

Asset table with scope status, source, and last-seen date.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
