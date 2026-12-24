# Analyse d'incident : retour de matériel impossible en 1.2.0

## 1. Gravité

**SEV2.** Une fonction majeure, le retour de matériel, ne marche plus. Ce n'est pas une SEV1 : les prêts et la liste du matériel fonctionnent, et aucune donnée n'est perdue.

## 2. Première action

Revenir à la version précédente, la 1.1.0, avec **Actions → Livraison → Run workflow**.

C'est le plus rapide : l'image existe déjà, et notre retour arrière a pris 36 secondes. La 1.1.0 n'utilise pas la colonne `date_retour`, elle fonctionne donc avec la base actuelle. On cherche la cause ensuite, une fois le service rétabli.

## 3. Pourquoi le staging n'a rien révélé

`schema.sql` n'est exécuté que sur un volume vide. La base de production existait déjà : le script n'a pas été rejoué et la colonne n'a pas été ajoutée.

Le staging a le même fichier Compose, mais pas le même volume. Le plus probable est que sa base avait été recréée (`down -v`) : le nouveau script s'est exécuté et la colonne existait.

Si sa base était ancienne elle aussi, l'erreur y était présente mais personne n'a testé un retour. Le job est resté vert, car `/api/health` n'utilise pas la base.

## 4. Facteurs contributifs

- Le projet n'a pas de système de migration : modifier `schema.sql` ne change pas une base existante.
- La vérification après déploiement ne teste que `/api/health`, qui n'utilise pas la base.
- La CI et le staging partent d'une base neuve, alors que la production a une base ancienne.

## 5. Actions correctives

| Action                                                                                                      | Type     |
| ----------------------------------------------------------------------------------------------------------- | -------- |
| Utiliser des migrations, exécutées à chaque déploiement, pour modifier une base existante                   | Prévenir |
| Tester un prêt et un retour en staging après chaque déploiement, sans recréer la base                       | Détecter |
| Rendre chaque changement de base compatible avec la version précédente, pour toujours pouvoir revenir en arrière | Atténuer |

## 6. Message aux utilisateurs

> **[09:35] Incident en cours – PrêtMatos**
> Depuis 08:58, le retour d'un matériel échoue. Les prêts et la liste du matériel fonctionnent, et aucune donnée n'est perdue. Nous revenons à la version précédente. Prochain message à 09:55, ou avant si le service est rétabli.
