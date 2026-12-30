---
name: verify
description: "Verify changes to rainkeeper with ruff lint and import smoke checks. Skip for docs-only edits."
user-invocable: true
---

Verify changes end to end before reporting completion. Automated checks mirror `.github/workflows/ci.yml`; never hit the live Raindrop.io API from automated checks.

## Automated checks (always run)

1. **Lint:** `ruff check src/`
2. **Import smoke test (dummy token, no API calls):**
   `RAINDROP_ACCESS_TOKEN=ci-dummy-token python3 -c "from rainkeeper import server; print('OK')"`
3. **Tests (if present/added):** Run `pytest` when unit tests exist under `tests/`.

## Interactive checks (when UI/CLI changed or requested)

4. **Safe tool contract check:** Confirm `list_collections` is still documented/invoked before move operations, and that collection move payloads keep the `{"collection": {"$id": n}}` format (not `{"collectionId": n}`).
5. **Try to break it:** Test missing token failure at startup, invalid numeric collection ID handling, and empty search results using a mocked HTTP transport.

## Reporting

6. **Report accurately:** State exactly which commands and checks ran, what passed or failed (with exact error text if any), and note any skipped interactive checks in one line.
