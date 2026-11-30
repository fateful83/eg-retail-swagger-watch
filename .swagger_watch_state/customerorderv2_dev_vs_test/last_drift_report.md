# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-11-30T04:36:05Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `5ef99f23aeca0eaf25f41364b67faf59f0a3de34fd731a27a09c244411898a5a`
- TEST hash: `65c54a695d54e1c125bc61290cf3fbeeaf2f1a4b98b787c16dca2575ac4e5740`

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
