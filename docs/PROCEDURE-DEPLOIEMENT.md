# Procédure de déploiement

## 1. Environnements

|                 | Staging                                     | Production                             |
| --------------- | ------------------------------------------- | -------------------------------------- |
| Où              | La VM Debian, projet `pretmatos-staging`    | La même VM, projet `pretmatos-prod`    |
| Adresse         | http://192.168.1.200:8090                   | http://192.168.1.200:8091              |
| Port            | 8090                                        | 8091                                   |
| Déploiement     | Automatique à chaque fusion sur `main`      | Sur un tag `vX.Y.Z`, ou avec le bouton |
| Version         | `sha-` + début du commit, ex. `sha-78b7014` | Numéro de version, ex. `1.0.0`         |
| Base de données | MySQL, avec son propre volume               | MySQL, avec son propre volume          |

La version en cours s'affiche sur `/api/health`.

## 2. Prérequis

**Accès**

- Le dépôt GitHub `pretmatos`, avec le droit de fusionner et de créer des tags.
- Être approbateur de l'environnement `production` sur GitHub.
- La VM, en SSH.

**Runner**

- La VM est démarrée.
- Le runner apparaît en **Idle** dans GitHub

**Environnements et secrets**

| Environnement | Secret        | Rôle                                        |
| ------------- | ------------- | ------------------------------------------- |
| `staging`     | `DB_PASSWORD` | Mot de passe de la base MySQL de staging    |
| `production`  | `DB_PASSWORD` | Mot de passe de la base MySQL de production |

Les deux mots de passe sont différents.

**Image**

- Le paquet `ghcr.io/kdauvergne/pretmatos-api` est public : la VM le télécharge sans se connecter.

## 3. Déployer une nouvelle version

1. Créer une branche, faire les modifications, puis les pousser :
   ```bash
   git switch main
   git pull
   git switch -c ma-branche
   git add .
   git commit -m "Ma modification"
   git push -u origin ma-branche
   ```
2. Ouvrir la pull request sur GitHub.
   → Les checks « Lint et tests unitaires » et « Tests d'intégration (MySQL) » passent au vert.
3. Fusionner la pull request.
   → Dans l'onglet Actions, le workflow « Livraison » déploie le staging, qui affiche la nouvelle version `sha-...`.
4. Vérifier le staging (section 4).
5. Créer le tag de la nouvelle version :
   ```bash
   git switch main
   git pull
   git tag -a v1.2.0 -m "Version 1.2.0"
   git push origin v1.2.0
   ```
   → Le job « Déployer en production » attend une approbation.
6. Cliquer sur **Review deployments**, cocher `production`, puis approuver.
   → Le job passe au vert et la production affiche `1.2.0`.

## 4. Vérifier

```bash
curl http://192.168.1.200:8090/api/health
curl http://192.168.1.200:8090/api/materiels
```

- `/api/health` affiche `"status":"ok"` et la bonne version.
- `/api/materiels` affiche la liste du matériel : l'API communique avec la base.

## 5. Revenir en arrière

**En production**

1. Onglet **Actions → Livraison → Run workflow**.
2. Saisir la version précédente sans le `v`, par exemple `1.0.0`, puis lancer.
3. Approuver le déploiement.
4. Corriger ensuite le bug et publier une nouvelle version.

**En staging**

1. Trouver la fusion fautive, par exemple `78b7014` :
   ```bash
   git switch main
   git pull
   git log --oneline --merges -5
   ```
2. L'annuler sur une nouvelle branche :
   ```bash
   git switch -c annulation
   git revert -m 1 78b7014
   git push -u origin annulation
   ```
3. Ouvrir la pull request et fusionner : le staging se met à jour tout seul.

**Limites**

- On ne peut revenir qu'à une version publiée sur GHCR : la plus ancienne est la `1.0.0`.
- Seule l'API revient en arrière : les données et les tables de la base ne changent pas.

## 6. En cas d'incident

Si le problème vient de la dernière version, tout d'abord revenir en arrière (section 5).

**Où lire les logs**

- **GitHub** : onglet Actions, ouvrir le job en échec.
- **Conteneurs**, sur la VM (pour le staging, remplacer `pretmatos-prod` par `pretmatos-staging`) :
  ```bash
  sudo docker compose -p pretmatos-prod ps
  sudo docker compose -p pretmatos-prod logs api
  sudo docker compose -p pretmatos-prod logs db
  ```
- **Runner**, sur la VM :
  ```bash
  systemctl list-units 'actions.runner*'
  sudo journalctl -u 'actions.runner*' -n 50
  ```

**Qui prévenir**
Key-Sône Dauvergne
