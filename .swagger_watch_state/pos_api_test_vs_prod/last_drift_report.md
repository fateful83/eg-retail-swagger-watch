# TEST vs PROD drift detected: POS API

- Time: 2026-11-29T04:02:06Z
- Severity: non_breaking
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://posapi.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `162f7ad80b9676653e29a8954f9d95ddb7476eae7ba8fbcbdf507d5aed08bec2`
- PROD hash: `c09479d5849040b3dd3edcff645d2875266607d765a7a2f12312c883e745d41b`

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
