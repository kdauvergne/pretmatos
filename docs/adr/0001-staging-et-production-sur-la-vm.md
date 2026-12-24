# ADR 0001 : Héberger le staging et la production sur la même VM

Statut : acceptée (24/12/2026)

## Contexte

PrêtMatos a besoin d'un staging et d'une production, chacun avec sa base MySQL. Nous n'avons qu'une seule VM, et pas de budget pour un hébergement externe.

## Décision

Les deux environnements tournent sur la VM Debian, avec le même fichier `docker-compose.deploy.yml`. Ils sont séparés par leur projet Compose (`pretmatos-staging` et `pretmatos-prod`), leur port (8090 et 8091), leur volume et leur mot de passe.

## Conséquences

+ Aucun coût supplémentaire.
+ Le staging ressemble beaucoup à la production : même machine, même fichier, même image.
+ Un seul runner suffit pour les deux.
- Si la VM tombe, les deux environnements tombent.
- Ils partagent les mêmes ressources : un problème en staging peut ralentir la production.
- L'application n'est accessible que depuis le réseau local.
