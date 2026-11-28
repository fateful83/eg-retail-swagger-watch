# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-11-28T23:01:01Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `941037eff3a19600975c7af395968d305c9cac92b08fe60764490b88a422370d`
- TEST hash: `840a0b43d97fecf2a9c667ec52baa04f9f76aa0e3b459016e4ddc5ca88405c71`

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
