---
name: tech-fingerprinting
description: Identify frameworks, servers, and versions from public signals.
---

# tech-fingerprinting

## When to use

Use this skill to identify frameworks, servers, and versions from public signals. Work only on targets you are authorized to test.

## Steps

1. Read response headers, error pages, and asset naming patterns.
2. Match versions against known advisory ranges.
3. Note WAF and CDN presence before choosing test techniques.
4. Confirm fingerprints with two independent signals where possible.

## Evidence to record

Technology table with version evidence and confidence level.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
