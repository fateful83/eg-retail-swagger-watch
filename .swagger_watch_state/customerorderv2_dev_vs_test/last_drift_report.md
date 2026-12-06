# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-06T04:22:57Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `4a8d3642c164aff46e04c1d134b28116465913cf01abfb6392c512ac78192cca`
- TEST hash: `b39043e007863ebe0122b0301b542734c6822e2cd64f6279b639b130be4b479f`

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
