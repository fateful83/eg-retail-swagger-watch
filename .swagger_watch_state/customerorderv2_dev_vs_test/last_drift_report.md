# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-09T02:56:52Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `5b7e81fa8d79c38a075e60d221cd3e431a4b300747cfa1dc41b2482c08acb194`
- TEST hash: `21ec39115f3a1257957b1a2dd23fa8496283f0cb18f7cdacc72b4d99debf8bf6`

## Summary
- Only in DEV: 1
- Only in TEST: 0
- Present in both but different: 1

## Only in DEV
- POST /api/gateway/Orders/search

## Only in TEST
- None

## Different in DEV and TEST
- GET /api/gateway/Orders
