# TEST vs PROD drift detected: POS API

- Time: 2026-12-01T07:57:15Z
- Severity: non_breaking
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://posapi.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `80947ee6cb7cb9cadb045ea43473dd8ed4d229f855ea400e29a7df17dc7991a6`
- PROD hash: `f300f36de709ae8eb156da91b158d086ce51b19d053aac9fb8836a1a1be5d26b`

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
