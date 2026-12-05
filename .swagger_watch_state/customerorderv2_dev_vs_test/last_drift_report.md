# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-05T14:46:06Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `0b6b7916b1ac90b79585f72c8a2928223c3bc0371d670c50af543b412b72905c`
- TEST hash: `34ad5ea633c61db0ec36732bad8f63c4c7b6507212a537d51fa17a5fcea4ec59`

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
