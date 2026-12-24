# Plan de tests

| Route ou règle                | Test unitaire ?   | Test d'intégration ? | Commentaire                                                                    |
| ----------------------------- | ----------------- | -------------------- | ------------------------------------------------------------------------------ |
| GET /api/health               | Oui (app.test.js) | Non                  | Teste la réponse ok avec la version                                            |
| Emprunteur vide -> 400        | Oui (app.test.js) | Non                  | Teste la réponse 400 si emprunteur vide                                        |
| GET /api/materiels            | Oui (app.test.js) | Oui (prets.test.js)  | Teste la réponse avec la disponibilité du matériel                             |
| POST /api/prets               | Oui (app.test.js) | Oui (prets.test.js)  | Teste la réponse 201 avec le materielId et l'emprunteur                        |
| PUT /api/prets/:id/retour     | Oui (app.test.js) | Oui (prets.test.js)  | Teste la réponse 200, que le rendu soit validé et la disponibilité du matériel |
| Un matériel déjà prêté -> 409 | Oui (app.test.js) | Oui (prets.test.js)  | Teste la réponse 409 si déjà un emprunteur pour le même id matériel            |
| Un prêt déjà rendu -> 409     | Non               | Non                  | Aucun test                                                                     |

### Ce qui n'est pas testé

- Un prêt déjà rendu (409)
- Emprunteur vide (400) : pas de test d'intégration avec la base
- Un prêt d'un matériel inexistant (404) : pas de test d'intégration avec la base

### Recette manuelle sur le staging

- GET /api/health répond ok avec la version déployée
- GET /api/materiels affiche les six matériels
- Prêter un matériel répond 201 et il est devient indisponible
- Rendre le matériel répond 200 et il devient disponible
