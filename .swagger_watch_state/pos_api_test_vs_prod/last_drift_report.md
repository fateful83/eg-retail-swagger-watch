# TEST vs PROD drift detected: POS API

- Time: 2026-11-29T23:23:28Z
- Severity: non_breaking
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://posapi.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `3cb9a72fdab81e6080d0ed9ce375114c321973bf14a250fdc749488bcedba679`
- PROD hash: `7ea534c1c6113b88d2e60f6c7014a3504ea0bb25a655de8c5a495dec45defbd6`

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
