# TEST vs PROD drift detected: POS API

- Time: 2026-11-30T17:31:05Z
- Severity: non_breaking
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://posapi.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `eda96beb2d9fc544303acf882a36df7062827e0638e8f530728ed663b5dd7fec`
- PROD hash: `4ab3ba1cff1f6df678ac668cf9117d00ba6ec3f0d03219365bc15ab5db280a0e`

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
