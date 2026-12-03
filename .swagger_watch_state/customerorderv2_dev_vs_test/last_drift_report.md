# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-03T13:55:31Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `111edc142f9ad2d5bf5497d6e22aa9d1e732d7ec15272facdcee28966b1dd637`
- TEST hash: `21fe7a92c0d824f9cec83d5363a0a76b8539fe5122e74968c0517a4853a0c90a`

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
