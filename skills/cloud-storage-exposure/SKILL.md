---
name: cloud-storage-exposure
description: Check public cloud storage naming patterns tied to the target.
---

# cloud-storage-exposure

## When to use

Use this skill to check public cloud storage naming patterns tied to the target. Work only on targets you are authorized to test.

## Steps

1. Derive bucket name candidates from brand and app names.
2. Check existence and listing behavior with read-only requests.
3. Never download other people's files; a listing response is enough proof.
4. Record region, permissions observed, and timestamp.

## Evidence to record

Bucket names tested, responses, and permission summary.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
