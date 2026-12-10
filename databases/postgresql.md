# POSTGRESQL

Les atouts majeurs de PostgreSQL: il s'agit d'un système de gestion de base de données gratuit, extrêmement robuste et soutenu par une communauté mondiale hautement qualifiée.

### Modèle open source
**Coût et licence**
PostgreSQL est régie par une licence très permissive (similaire à BSD). Son utilisation est gratuite, aussi bien pour le coeur du système que pour les extensions.

**Communauté et innovation**
La communauté qui soutient le projet est importante; ce qui fait que le projet évolue à un rythme surpassant celui des éditeurs commerciaux, garantissant des mises à jour constantes et des algorithmes optimisés.

### Extensibilité
**Personnalisation**
PostgreSQL est écrit principalement en C (son coeur, son moteur d'exécution de requêtes, son système de stockage). C'est ce choix qui lui confère ses hautes performances, sa stabilité.
Il est possible d'intégrer presque n'importe quel langage de programmation (Python, Perl, JS, etc.) et de créer des fonctions, types de données ou agrégats sur mesure.
PostgreSQL a été pensé pour être extensible et dispose d'une architecture concue pour acceuillir des langages dit "procéduraux" (PL). Il permet aux dévs d'écrire des fonctions utilisateur et des déclencheurs (triggers) directement dans le langage de leur choix, qui seront exécutés côté serveur. L'intégration d'autres langages dans le moteur de BDDs permet de
* réduire la latence réseau: exécuter le code là oû résident les données
* réutiliser les libs tierces directement sur les tables de la base
* contourner les limitations dûes à SQL (pouvoir faire des boucles ou des structures de contrôle avancées)  

Voici comment cette intégration est possible:
* Ecrire en C un gestionnaire d'appels (Call Handler) et en faire une lib Linux ou Windows: un composant qui intercepte l'appel de fonction venant de la BDD, convertit les arguments SQL dans le format du langage externe, exécute le script et convertit à nouveau le résultat en type de données SQL
* Activer cette lib via SQL: Il faut installer la lib sur le serveur physique puis activer le langage avec une simple commande déclarative `CREATE EXTENSION plpython3u`.
* Usage de la lib: L'utilisateur peut écrire ses fonctions avec la syntaxe `CREATE FUNCTION ... LANGUAGE plpython3u`.

Exemples de langages intégrés: `PL/pgSQL`, `plpython3u`, [`plv8`](https://plv8.github.io/).

**Fédération de données**
Il est possible d'interroger des systèmes externes de manière transparente en utilisant les __Foreign Data Wrappers (FDW)__.
Autrement dit, les FDW permettent à la BDD de se connecter à des sources de données externes et de les interroger avec des requêtes SQL comme s'il s'agissait de tables locales. Ici, PostgreSQL ne stocke pas les données externes, juste la définition de la connexion et la structure de la table distante. Les FDW transforment PostgreSQL en un hub central: on peut écrire une seule requête SQL qui effectue une jointure entre une table PostgreSQL locale, une BDD MySQL distante et un fichier CSV stocké sur le serveur.
Avantages: plus besoin de processus ETL pour aggréger des données de plusieurs sources différentes & simplification de process de migration de données

Quelques exemples de FDW: `postgres_fdw` pour connecter 2 BDDs PostgreSQL, `file_fdw` pour interroger un fichier texte, CSV ou JSON, `mongo_fdw`/`redis_fdw` pour s'interconnecter avec le monde du noSQL.

**Ecosystème riche**
PostgreSQL permet de prendre en charge nativement du JSON, du XML. Certaines extensions majeures comme `PostGIS` (qui offre des capacités de cartographie et d'enrichissement de données inégalées sur le marché) pour les données spatiales sont compatibles avec PG.

### Performances, architecture
**Optimisation matérielle et réplication avancée**
Pour exécuter une requête SQL et l'optimiser, PostgreSQL s'appuie sur un optimiseur basé sur les coûts. Cet optimiseur simule différents scénarios d'exécution et choisit le moins coûteux en ressources.

PG supporte l'exécution parallèle, le partitionnement, le sharding, le cache et le maintien de processus de manière non-bloquante. PG propose des réplications logiques, physiques en streaming et bidirectionnelles.
* Exécution parallèle: Pour les grosses requêtes, PG sait répartir la charge sur plusieurs coeurs CPU (le temps d'exécution peut être divisé par le nbre de coeurs alloués). PG peut lancer plusieurs workers en plus du worker principal pour paralléliser le scan de table (`Parallel Sequential Scan`), les jointures (`Parallel Hash Join`, `Parallel Merge Join`) et des agrégations.
* Partitionnement déclaratif: PG sait découper une table géante en sous-tables physiques plus petites et digestes tout en conservant une table parente unique pour l'application.
* Sharding: En combinant le partionnement et le FDW `postgres_fdw`, PG sait distribuer des morceaux de données (les shards) sur plusieurs serveurs physiques distincts. Chaque serveur traite sa portion de données en parallèle et le serveur central se contente d'assembler les résultats finaux.
* Le caching: PG utilise une variante de l'algorithme LRU (least recently used) pour faire un cache dans la mémoire vive.
* Les processus non bloquants (MVCC et concurrence): 
    * Pas de verrouillage entre lecteurs et rédacteurs: Lors d'une transaction qui modifie une ligne, PG ne verrouille pas la table mais crée une nouvelle version de la ligne. Les process qui lisent la table au même moment continuent de voir l'ancienne version de la table (un instantané cohérent de la base)
    * Le mot-clé `CONCURRENTLY`: Pour les opérations critiques en production, il faut utiliser ce mot-clé pour faire des actions sans bloquer les opérations en cours. `CREATE INDEX CONCURRENTLY` permet de construire un index sur une table de prod sans bloquer les requêtes d'`INSERT`, `UPDATE` ou `DELETE` en cours.
    * Le processus de nettoyage (VACUUM): Après chaque commit, le MVCC accumule les anciennes versions de lignes. Pour nettoyer ces "lignes mortes", PG lance des process d'arrière-plan asynchrones sans interrompre l'activité de l'application.

**Indexation** 
PG offre plusieurs types d'index (GiST, B-Tree, GIN, etc.) combinables avec de la recherche plein texte ou des index partiels.
* B-Tree (Balanced Tree): c'est l'index utilisé pour les clés primaires ou un index classique sans spécifier de type.
* GIN (Generalized Inverted Index): c'est l'index pour les colonnes où une seule cellule contient en réalité plusieurs éléments distincts. Idéal pour les documents JSONB, les tableaux et la recherche textuelle globale (Full-Text Search)
* BRIN (Block Range Index): c'est l'index pour les tables gigantesques. Il regroupe les lignes par blocs physiques et ne stocke que 2 valeurs: le min et le max.
* GiST (Generalized Search Tree): Il permet d'indexer les données complexes, les coordonnées géographiques, les types géométriques, les intervalles de temps ou de nombre.
* SP-GiST (Space-Partitioned GiST): Il est optimisé pour les structures de données dont l'espace peut-être partitionné de manière asymétrique ou non équilibrée (les numéros de téléphone, les adresses IP, les arborescences de répertoires textuels)

### Fiabilité et qualité
**Qualité**
Zéro bug toléré. Une nouvelle version n'est publiée que lorsque tous les tests de régression passent.
**Prêt pour l'avenir**
Internationalisation native et compatibilité totale avec les architectures cloud modernes (Kubernetes, Ansible)
## Comparaison avec d'autres systèmes de gestion de BDD
### Comparaison avec MySQL
MySQL appartient à Oracle qui réserve certains outils de monitoring, de sécurité ou de sauvegarde à ses clients Entreprise.

MySQL possède une architecture multi-thread qui le rend très léger et rapide pour des requêtes simples et répétitives. Mais PG excelle dans le traitement de requêtes complexes, les lourdes jointures et les écritures concurrentes.
MySQL est moins extensible que PostgreSQL. MySQL est également moins outillé en termes d'index que PostgreSQL.


Sources: 
* [PostgreSQL is the world's best database](https://www.enterprisedb.com/blog/postgresql-worlds-best-database)
* [Just use PostgreSQL](https://mccue.dev/pages/8-16-24-just-use-postgres)