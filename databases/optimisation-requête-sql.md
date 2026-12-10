# Optimisation des requêtes SQL

## Arrêter l'usage de SELECT *
`SELECT *` charge inutilement des colonnes parfois volumineuses. Il faut charger uniquement les colonnes dont on a besoin. Les avantages: 
* moins de données transférées entre le disque, la mémoire et le réseau
* les index couvrants deviennent possibles.

## Utiliser EXPLAIN
`EXPLAIN ANALYZE` affiche le plan d'exécution de la requête.
Les différentes opérations à lire dans le plan d'exécution:
* Seq scan: parcours séquentiel de toute la table
* Index scan: usage d'un index
* Index only scan: réponse uniquement via l'index
* Nested loop: boucle imbriquée pour les jointures
* Hash join: table de hachage pour les jointures
* Sort: tri en mémoire ou sur le disque

## Créer les bons index
Les index sont la base de toute optimisation. Sans eux, le planificateur de requêtes scanne toute la table.
L'ordre des colonnes dans un index composé est crucial. Un index composé est utilisable si la requête filtre sur un préfixe gauche des colonnes de l'index

Les index sont très optimisés pour la lecture mais ralentissent l'écriture de la donnée.
Erreurs fréquentes: 
* indexer des colonnes non sélectives
* multiplier les index
* mauvais ordre des colonnes dans les index composés

## Eviter les fonctions sur les colonnes indexées
Eviter les tranformations sur les colonnes indexées. Appliquer une fonction (ex.: DATE, YEAR, CAST, LOWER, SUBSTRING) sur une colonne empêche l'usage de l'index.

## Optimiser les jointures
* Indexer les colonnes de jointure
* Réduire les données avant la jointure (filtrer puis joindre)
* Choisir le bon type de jointure (Une jointure interne est généralement plus performant que les jointures externes)
* Joindre les tables uniquement sur une clé (primaire ou étrangère)
* Utiliser les CTE (common table expressions)

## Utiliser EXISTS au lieu de IN pour les grosses sous-requêtes
`IN` est rapide pour de petites listes mais il doit collecter toutes les valeurs avant toute chose. `EXISTS` s'arrête dès qu'il trouve une correspondance. Eviter d'utiliser `WHERE IN` quand on peut utiliser `WHERE EXISTS`.

## LIMIT et pagination efficace
Eviter les grands offsets.

## Batch processing pour les UPDATE/DELETE massifs
Avantages du traitement par lots:
* pas de verrouillage prolongé
* les autres requêtes continuent de fonctionner
* les logs de transaction restent gérables

## Partitionnement de table
Le partitionnement divise physiquement une grande table en tables plus petites.
Types de partitionnement:
* Partitionnement par range
* Partitionnement par hash
* Partitionnement par liste

Les avantages du partitionnement:
* partition pruning: les requêtes sont 10 à 100x plus rapides
* maintenance parallèle: `VACUUM`, `REINDEX` par partition
* requêtes parallèles: travail distribué sur plusieurs partitions

## Matérialiser les calculs fréquents