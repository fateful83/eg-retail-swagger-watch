# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-04T09:20:21Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `afcf3cbb3b0804d12a4aa8b668b18f3a94878e8d2d215d697399491db6e4df7f`
- TEST hash: `de0cd47ceb9c46caf3af488a481c6e45b42acdd67ecd234aa583ea4f363b5fed`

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
