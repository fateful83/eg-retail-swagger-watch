# TEST vs PROD drift detected: POS API

- Time: 2026-12-05T14:46:20Z
- Severity: non_breaking
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://posapi.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `a93099c830a6dbce2310dba554e68be5de2af6487ddc9e98261239fc2ae25edc`
- PROD hash: `2f78cf2ed418d4183f0fa8f7c73a65d67e9910ef3392efeb43227ecbba15a249`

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
