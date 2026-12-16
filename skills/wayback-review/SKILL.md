---
name: wayback-review
description: Use web archives to see removed pages, old parameters, and past scope.
---

# wayback-review

## When to use

Use this skill to use web archives to see removed pages, old parameters, and past scope. Work only on targets you are authorized to test.

## Steps

1. List archived URLs for in-scope hosts.
2. Look for old admin paths, parameters, and API versions.
3. Check whether archived endpoints still respond today.
4. Treat archived content as leads, not proof of current behavior.

## Evidence to record

Archived URL list, interesting paths, and current-status checks.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
