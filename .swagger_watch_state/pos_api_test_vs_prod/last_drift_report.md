# TEST vs PROD drift detected: POS API

- Time: 2026-12-06T04:23:19Z
- Severity: non_breaking
- TEST Swagger URL: https://posapi.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://posapi.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `24fadc3fa1ec02123cfca58050ebad7db55b79de22c7ade6f73758d468721c48`
- PROD hash: `8dc8d06544f26eb26aba87af80fe29d06779cc8a4a394e33b6afad1ba7bf8121`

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
