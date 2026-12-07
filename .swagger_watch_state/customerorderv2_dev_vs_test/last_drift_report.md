# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-07T17:38:29Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `d2f75d6dcda361f641bc0e6a0fc1200a81a7fa6a88107ccee8211a2c0dd598fb`
- TEST hash: `ea39d10c4a41d4bd95b06d4920e0118a6e9668674077fa4534618a87f13f212b`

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
