# Dossier CI/CD de PrêtMatos

## 1. L'application

PrêtMatos gère les prêts de matériel du centre de formation. Elle a deux composants :
- **l'API** : Node.js et Express, elle contient les règles de prêt et de retour ;
- **la base** : MySQL 8.4, elle stocke le matériel et les prêts.

## 2. La chaîne, du commit à la production

```mermaid
flowchart LR
    A[Pull request] --> B[CI] --> C[Fusion sur main] --> D[Image] --> E[Staging]
    E --> F[Tag vX.Y.Z] --> G[Image] --> H[Approbation] --> I[Production]
```

## 3. Les workflows

**CI** (`ci.yml`) : à chaque pull request et à chaque push sur `main`.

| Job                         | Rôle                                      | Ce qui le fait échouer                                    |
| --------------------------- | ----------------------------------------- | --------------------------------------------------------- |
| Lint et tests unitaires     | Vérifie le code sans base                 | Erreur de lint, test en échec, moins de 70 % de couverture |
| Tests d'intégration (MySQL) | Vérifie l'API avec une vraie base MySQL   | Base indisponible, test en échec                          |

**Livraison** (`livraison.yml`) : à chaque push sur `main`, à chaque tag `vX.Y.Z`, ou à la main.

| Job                    | Quand                 | Ce qui le fait échouer                                                 |
| ---------------------- | --------------------- | ---------------------------------------------------------------------- |
| Image                  | Push sur `main`, tag  | Erreur de build, faille haute ou critique corrigeable trouvée par Trivy |
| Déployer en staging    | Push sur `main`       | Conteneur qui ne démarre pas, mauvaise version sur `/api/health`       |
| Déployer en production | Tag ou bouton         | Approbation refusée, conteneur qui ne démarre pas, mauvaise version    |

## 4. Les environnements

Staging et production tournent sur la même VM, avec le même fichier `docker-compose.deploy.yml`.

|                | Staging             | Production       |
| -------------- | ------------------- | ---------------- |
| Projet Compose | `pretmatos-staging` | `pretmatos-prod` |
| Port           | 8090                | 8091             |
| Base et volume | Les siens           | Les siens        |
| Mot de passe   | Le sien             | Le sien          |
| Approbation    | Non                 | Oui              |

## 5. La sécurité

**Secrets**

| Nom            | Où                                         | Rôle                                |
| -------------- | ------------------------------------------ | ----------------------------------- |
| `DB_PASSWORD`  | Environnements `staging` et `production`   | Mot de passe de la base             |
| `GITHUB_TOKEN` | Fourni par GitHub à chaque exécution       | Publier l'image sur GHCR            |

**Permissions** : les workflows ont seulement le droit de lire le code. Seul le job « Image » peut publier (`packages: write`).

**Runner**
- Il tourne avec un utilisateur dédié, sans `sudo`.
- Les workflows venus de forks demandent une approbation.
- Les pull requests sont testées sur les machines de GitHub, pas sur la VM.
- Limite : l'utilisateur est dans le groupe `docker`, ce qui revient à avoir les droits root sur la VM.

**Image** : scannée par Trivy avant publication, lancée avec l'utilisateur `node`, sans mot de passe à l'intérieur.

## 6. Les vérifications après déploiement

- Docker attend que la base et l'API soient saines (`--wait`).
- Le workflow vérifie que `/api/health` annonce la bonne version.
- La recette manuelle de `PLAN-DE-TESTS.md` complète le tout : `/api/health` n'utilise pas la base et ne suffit donc pas.
