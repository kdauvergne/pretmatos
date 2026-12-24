# Partie 1 — Prise en main et plan de tests

## Commandes lancées :

`npm run test:unit `

✓ tests/unit/app.test.js (8 tests) 25ms
✓ tests/unit/regles.test.js (9 tests) 2ms

- Test Files 2 passed (2)
- Tests 17 passed (17)

`DB_PORT=3307 DB_USER=pretmatos DB_PASSWORD=Pr3tM@tos-dev DB_NAME=pretmatos npm run test:integration`

✓ tests/integration/prets.test.js (4 tests) 59ms
✓ Le matériel, avec MySQL (1)
✓ liste le matériel du jeu de données, tout disponible 25ms
✓ Les prêts, avec MySQL (3)
✓ enregistre un prêt et rend le matériel indisponible 15ms
✓ refuse de prêter un matériel déjà prêté (409) 8ms
✓ enregistre le retour : le matériel redevient disponible 9ms

- Test Files 1 passed (1)
- Tests 4 passed (4)
