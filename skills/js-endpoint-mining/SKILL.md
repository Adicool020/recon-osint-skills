---
name: js-endpoint-mining
description: Extract API endpoints and routes from public JavaScript bundles.
---

# js-endpoint-mining

## When to use

Use this skill to extract API endpoints and routes from public JavaScript bundles. Work only on targets you are authorized to test.

## Steps

1. Download bundles from in-scope pages and beautify them.
2. Grep for fetch, axios, route tables, and embedded config.
3. Collect endpoints with methods and required parameters.
4. Verify each endpoint exists with a harmless request to your own session.

## Evidence to record

Endpoint list with method, parameters, and verification status.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
