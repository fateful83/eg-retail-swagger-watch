# TEST vs PROD drift detected: POS API

- Time: 2026-12-04T09:20:37Z
- Severity: non_breaking
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://posapi.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `4843d44ebcd5a3bbec03f651a0279f2e99fc0a544ac95a80de8ad623888a8464`
- PROD hash: `90044c4dd66f1f3d230fe4ceeb0aea8a04c682feeab8bac0fe39e1c33afd6b27`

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
