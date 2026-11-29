# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-11-29T14:37:31Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `a06d5042264d7b7411a371b977171a591e85fb961bb084f542dca049cb75c0af`
- TEST hash: `bfb72b0429cda14021517da0178787b1c95d86a319927c6904fc867d42930115`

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
