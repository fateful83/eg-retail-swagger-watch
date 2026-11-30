# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-11-30T17:30:47Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `128434e3848e0cdae41d33843f9e3552977c61b9645a37eb744d388d82e1fcb9`
- TEST hash: `673778795ed040ea3421a3aeefe9b88bc27879cb6132288f5b8c98a3c96d72db`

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
