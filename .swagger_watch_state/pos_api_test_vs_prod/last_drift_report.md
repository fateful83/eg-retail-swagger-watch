# TEST vs PROD drift detected: POS API

- Time: 2026-12-07T04:45:22Z
- Severity: non_breaking
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://posapi.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `bb39b421e91ecee3a1513f2c19d3a9bff924d9b9ef6d4829cb5ec03888081ec0`
- PROD hash: `af87d60af51cf03704ab2f2f5fc6f46e41b0b85f0ad17632d56e9a06af6c1e9c`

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
