# SQL - LES VERROUS OPTIMISTES ET PESSIMISTES DANS LES TRANSACTIONS

## Verrouillage optimiste (optimistic locking)
Le principe est de supposer que les conflits ne surviendront pas et gérer les conflits uniquement au moment de la validation. Aucune ressource n'est bloqué pendant la lecture. Si un conflit est détecté, la transaction est abandonnée et redémarrée. Pour détecter les conflits, le verrouillage optimiste utilise un horodatage ou un numero de version associé à chaque enregistrement en BDD.

Ce type de verrouillage trouve son utilité dans les
* environnements avec peu de conflits (ex.: applications web avec une faible conurrence sur les mêmes données)
* systèmes oû les transactions sont courtes et les verrous pessimistes trop coûteux

**Avantages**
Son principale avantage réside dans le fait quil permet d'éviter les blocages (deadlocks). D'autre part, il réduit la surcharge de verrouillage et de déverrouillage des données ce qui améliore les performances de la BDD.
**Inconvénients**
Il faut mettre en place une gestion explicite des conflits avec des retry de transactions. La fréquence des abandons et de redémarrages des transactions peut affecter l'expérience utilisateur. Il ne peut convenir dans les cas oû la cohérence des données est essentielle, ni dans les cas oû les conflits sont fréquents.

## Verrouillage pessimiste (pessimistic locking)
Le principe est de bloquer les données dès qu'elles sont lus ou modifiées pour éviter les conflits. On part de l'idée que les conflits sont fréquents et que les transactions doivent protéger les données auxquelles elles accèdent ou modifient.
Ce type de verrouillage est utilisé dans les cas de:
* transactions critiques oû les conflits sont probables (gestion de stock, réservation de billets, comptabilité)
* environnements avec peu de concurrence mais oû la cohérence est primordiale
**Avantages**
Son avantage principale est de garantir la cohérence et l'intégrité des données (les transactions peuvent garantir qu'aucune autre transaction ne peut interférer avec leurs modifications). Il réduit le nombre d'abandons et de redémarrages (pas de conflits entre transactions en attendant que les verrous soient libérés).
**Inconvénients**
Cependant le verrouillage pessimiste augmente le risque de blocages (deadlocks) si les verrous sont mal gérés. Il réduit aussi le parallélisme, car les données sont bloqués longtemps. De fait, il peut dégrader les performances et l'évolutivité de la base de données.

## Quand choisir l'un ou l'autre?
Il faut choisir un **verrouillage pessimiste** dans les cas de:
* données critiques (paiements, stocks)
* transactions longues ou complexes
* environnement avec beaucoup de concurrence

Il faut préférer un **verrouillage optimiste** dans les cas de:
* données peu contestées (profils utilisateurs, blogs)
* transactions courtes
* applications web avec des utilisateurs dispersés

## Les interblocages (deadlocks)
Ce problème survient lorsque deux transactions se bloquent mutuellement en attendant que l'autre libère un verrou. Les SGBDs comme PostgreSQL détectent automatiquement ces situations et annulent l'une des transactions impliquées.
Pour prévenir ces situations, il faut verrouiller les ressources dans un ordre systématiquement identique au sein de l'application, demander d'emblée le niveau de verrouillage le plus strict nécessaire et éviter les transactions trop longues en attente d'actions externes.

## Sources
* [Ce post LinkedIn sur les avantages et inconvénients du verrrouillage dans les transactions SQL](https://www.linkedin.com/advice/0/what-pros-cons-optimistic-pessimistic-locking-1c?lang=fr&originalSubdomain=fr)
* [La documentation de PostgreSQL sur les verrous](https://www.postgresql.org/docs/current/explicit-locking.html)
* [Ce post de blog sur les interblocages](https://www.compilenrun.com/docs/language/sql/sql-transactions/sql-deadlocks)