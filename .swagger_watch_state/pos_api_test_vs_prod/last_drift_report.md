# TEST vs PROD drift detected: POS API

- Time: 2026-12-05T04:48:49Z
- Severity: non_breaking
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://posapi.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `132e9d891110f6c1c76218429a3f459c802d60449ace9ee30a544da6a0bcc413`
- PROD hash: `4b885248557f6b896c1be6ca75000b8e8b5b4064e433d0058a3d30e2f535ef46`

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
