# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-01T07:57:02Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `7076fe8c8e8f3f33883ddb6db96a9d8192e8f9dd7745eed9b5aadee33b6af892`
- TEST hash: `9f6314b778fdd478aa774cf171eef43b05f6e5dd2c8451c62b8dfcf21cdf0866`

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
