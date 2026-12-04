# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-04T19:57:14Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `6529fc1e1961b75e82db9197b5bfea01f27d4dd320dafb1e6b6263513a88d00e`
- TEST hash: `d757a5900ec0622aab27af9cdaa39ef426c5c928ee287e45af9e5fb1d1ce0314`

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
