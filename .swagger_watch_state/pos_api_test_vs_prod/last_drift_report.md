# TEST vs PROD drift detected: POS API

- Time: 2026-11-29T14:37:41Z
- Severity: non_breaking
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://posapi.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `d9cc42e2af12a40df87d639bb92a2e3ea4afb3be9b4328badaae868bc13d56d7`
- PROD hash: `08541a36362305d434a96a25e245b2df691002080a31eeb196218718d3ea7f8f`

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
