# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-07T04:45:11Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `f82b0fbd52ad12c3f5da90e7df7e7d3289b515f4f4144e1f5eea37e9c5cbc00c`
- TEST hash: `801dc4047cb49699ca96780ffa1b4dfa3d35d3b959ce08bef30b24b3409116e0`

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
