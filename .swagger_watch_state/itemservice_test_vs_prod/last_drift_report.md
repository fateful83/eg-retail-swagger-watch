# TEST vs PROD drift detected: ItemService

- Time: 2026-12-08T17:15:49Z
- Severity: breaking
- TEST Swagger URL: https://itemservice.egretail-test.cloud/swagger/v1/swagger.json
- PROD Swagger URL: https://itemservice.egretail.cloud/swagger/v1/swagger.json
- TEST hash: `a9f195a304c758af5eab00fc12ec707696b8c9f1721ee2174ab1aeec76f18ffd`
- PROD hash: `c777a6d9db562b10259b4c4e49b753ecef3c57c6e97b0306689be4de0da6afb5`

## Summary
- Only in TEST: 0
- Only in PROD: 0
- Present in both but different: 11

## Only in TEST
- None

## Only in PROD
- None

## Different in TEST and PROD
- GET /api/ItemCategories
- GET /api/ItemCategories/{id}
- GET /api/ItemLists
- GET /api/Sizes
- GET /api/Sizes/{id}
- POST /api/ItemCategories
- POST /api/ItemLists
- POST /api/Sizes
- PUT /api/ItemCategories/{id}
- PUT /api/ItemLists/{id}
- PUT /api/Sizes/{id}
