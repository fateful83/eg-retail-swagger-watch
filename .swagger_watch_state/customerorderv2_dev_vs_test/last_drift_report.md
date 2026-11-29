# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-11-29T23:23:21Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `acefbbf6414a0329e18b946a5455def0d21a2bc7deb186fd3da7902adddeb866`
- TEST hash: `411182d945c948408f090bf0447524f8f55f7f43664e4563d13f0468419726fb`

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
