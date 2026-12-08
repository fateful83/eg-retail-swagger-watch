# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-08T17:15:47Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `2f95391d2ced09363e70cbd21d353600aac7ae7b133da9f96092c423c5563e4a`
- TEST hash: `c7336ecdfd623c89f3cc3038cdd803153324d1521ca787c5c8cb17724e382ed7`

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
