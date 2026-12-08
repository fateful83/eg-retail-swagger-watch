# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-08T05:49:29Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `8f8f1022a562bf0e29265931abbaa776b06a6a9b4a7b3f0c355bf82e6088aa58`
- TEST hash: `fe7a07a7347de9c7fa80670548d3c0e6b7e3d0e547ed69ef163ab3e45d1eaef6`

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
