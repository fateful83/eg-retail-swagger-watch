# TEST vs PROD drift detected: POS API

- Time: 2026-12-05T23:31:57Z
- Severity: non_breaking
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://posapi.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `ff53c0f86036d6858b80b0fdb0499763d941d2252f1666c4f7473f6149ae9c98`
- PROD hash: `52e4904ffb7436b4a3474f2df48419d04899e09b80ea2ee008784fdc43cab656`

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
