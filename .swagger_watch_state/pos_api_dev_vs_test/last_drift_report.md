# DEV vs TEST drift detected: POS API

- Time: 2026-12-03T13:55:43Z
- Severity: non_breaking
- DEV Swagger URL: https://posapi.egretail-dev.cloud/swagger/v1/swagger.json
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- DEV hash: `eec172687aa27ba282c86553a91d8d4d778ce1724c2c1f1e3715e68dfefe8166`
- TEST hash: `64e989e0bfaf3bb40b95fb2139353248a314a2abdfa6752b08f98edef6e15d3d`

## Summary
- Only in DEV: 1
- Only in TEST: 0
- Present in both but different: 0

## Only in DEV
- POST /api/ReceiptOnHold/CountOnHoldReceipts

## Only in TEST
- None

## Different in DEV and TEST
- None
