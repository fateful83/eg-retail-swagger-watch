# TEST vs PROD drift detected: POS API

- Time: 2026-12-02T09:33:00Z
- Severity: non_breaking
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://posapi.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `0984ad5c9cdcec05a09a6e57d4b72c71b9913fa2f3ab0a2b51b84cc73c59c70e`
- PROD hash: `34a5084be4c5af6df6bab99a26beed6d7dc1e3d96a8fd633f57c25ddc85c73ad`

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
