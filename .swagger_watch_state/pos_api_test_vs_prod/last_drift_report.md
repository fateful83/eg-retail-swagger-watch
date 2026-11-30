# TEST vs PROD drift detected: POS API

- Time: 2026-11-30T04:36:29Z
- Severity: non_breaking
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://posapi.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `3f3625c6adfe810b77329a7c6f0ba374e460b7241661c58af33e595e7e95cfa1`
- PROD hash: `defa3b3cc9ec3f72a0d13700f52c3a25be95d4d53cd0f755d1167f1291e42881`

## Summary
- Only in TEST: 1
- Only in PROD: 0
- Present in both but different: 0

## Only in TEST
- POST /api/ReceiptOnHold/CountOnHoldReceipts

## Only in PROD
- None

## Different in TEST and PROD
- None
