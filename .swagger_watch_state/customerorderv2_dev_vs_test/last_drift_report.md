# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-11-29T04:01:49Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `384d1d52db35258cd95d9b0d6298b82a4b213b4c89633b84452782c2b90e6abd`
- TEST hash: `8cfbcd5391663a0cb55c689522cf797743ddb1b381316f124033305de0708b4e`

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
