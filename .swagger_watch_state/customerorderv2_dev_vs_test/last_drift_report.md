# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-02T09:32:47Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `652d050c62ed7383b96ecab121df031754a8ed8b2caa9d51a11f6e72c9cd8e6b`
- TEST hash: `49df65983a8f85331a25ced7269800ddc5f5d90f8b5c778e132f6697cbb96585`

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
