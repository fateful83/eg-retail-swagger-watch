# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-06T23:41:09Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `221f116935aae98dc189c7d9bef23c639ffa2fc05545fbe2cfa93b74aa6eb625`
- TEST hash: `6d80bfa21ad0da2708eb7d82a6c861e03c5594aeaeaf71d29d93c83459ad6205`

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
