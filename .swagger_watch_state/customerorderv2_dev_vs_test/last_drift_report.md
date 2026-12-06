# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-06T14:46:31Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `14ca75c856a37dbb8617d6b095559d8b4908e9dc478ed977aaf3acb41b923774`
- TEST hash: `02e989db83837a7122d0f9720460d9923989884d69a460aedbb1221e13f0ab68`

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
