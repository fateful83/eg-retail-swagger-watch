# TEST vs PROD drift detected: POS API

- Time: 2026-12-07T17:39:03Z
- Severity: non_breaking
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://posapi.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `a62527a679c5324f0734ec8fab0123c01651719f09d5cf17db5a36381f6aff06`
- PROD hash: `fa3846f14e2d3881c39231548efefa2aa454dd68860e824ffda85b1744f026fc`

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
