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

## 3.1 Le Dockerfile

| N°  | Défaut trouvé                                                       | Famille          | Correction                                          |
| --- | ------------------------------------------------------------------- | ---------------- | --------------------------------------------------- |
| 1   | Mot de passe de la base écrit dans l'image (`ENV DB_PASSWORD`)      | sécurité         | Ligne supprimée et mot de passe fourni au lancement |
| 2   | Conteneur lancé en `root`                                           | sécurité         | `USER node`                                         |
| 3   | Tout le dossier est copié (`COPY . .`)                              | sécurité         | seul `src/` est copié                               |
| 4   | `node:latest` : la version de Node peut changer                     | reproductibilité | `node:26-alpine` : version fixe                     |
| 5   | `npm install` peut installer d'autres versions                      | reproductibilité | `npm ci`                                            |
| 6   | Code récupéré et copié avant l'installation                         | performance      | `package*.json` copiés en premier                   |
| 7   | image Node complète avec ses fichiers de dépendances : image lourde | performance      | Image `alpine` et `--omit=dev`                      |
| 8   | `CMD npm start` - > l'API ne s'arrête pas proprement                | exploitation     | `CMD ["node", "src/server.js"]`                     |

## 3.2 Le fichier .env

Problème : le fichier `.env` contient les mots de passe de la base et était suivi par Git dans le dépôt public. Le mot de passe était aussi écrit dans le README.

Correction : `.env` retiré du suivi (`git rm --cached`), ajouté au `.gitignore`, remplacé par `.env.example`. Mot de passe retiré du README.

Pourquoi ça ne suffit pas : le fichier reste toujours lisible dans l'historique Git. Il faut le changer le mot de passe et ne le réutiliser dans aucun environnement.

## 4.5 Retour arrière

- Clic sur « Run workflow » (version 1.0.0) : 14:26:42
- Production de nouveau en 1.0.0 : 14:27:18
- Durée : 36 secondes
