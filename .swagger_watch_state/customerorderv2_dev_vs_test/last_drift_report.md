# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-05T23:31:06Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `4f92e7515a93002ce1091ce33efd13f8927e52456dad050aaeac380826670e11`
- TEST hash: `4ae887d983ad562cb7ec4954b08a2756706f87a7d4299fcd6d144fadc76642ad`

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
