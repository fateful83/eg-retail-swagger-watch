# DEV vs TEST drift detected: CustomerOrderV2

- Time: 2026-12-05T04:48:47Z
- Severity: non_breaking
- DEV Swagger URL: https://customerorderv2service.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://customerorderv2service.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `81a0ef824188d930998cc76fad25f332bb5d0d354d41936496a179077296a60c`
- TEST hash: `61b6fb458b041dd4db7415aa56995842cfd05e7de69b86391cee073544229638`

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
