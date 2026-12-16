---
name: certificate-transparency
description: Mine certificate logs for new hosts and scope changes.
---

# certificate-transparency

## When to use

Use this skill to mine certificate logs for new hosts and scope changes. Work only on targets you are authorized to test.

## Steps

1. Query CT logs for the root domains in scope.
2. Diff results against your known asset list.
3. Watch for newly issued certificates as a change signal.
4. Verify new hosts are in scope before any active testing.

## Evidence to record

New hostnames, certificate dates, and scope decision per host.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
