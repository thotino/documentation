# POSTGRESQL SURVIVAL GUIDE
## Schémas et modélisation de base
La conception de schéma est une étape critique: elle est la plus difficile à modifier une fois l'application déployée.
Voici quelques règles de création de schémas:
* pour les clés primaires, privilégier les colonnes d'identité auto-incrémentées (`GENERATED ALWAYS AS IDENTITY`??) ou des UUIDs natifs
* pour la gestion du temps, privilégier le type `timestamptz` (avec fuseau horaire)
* concernant les contraintes, utiliser des clés étrangères avec `ON DELETE CASCADE` pour les tables à faible volume.
*  il est parfois préférable d'utiliser un champ `jsonb` pour aller plus vite ou simplifier l'accès aux données.

Exemple de schéma:
```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email TEXT UNIQUE NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,
    metadata JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## Optimisation des lectures, indexes et jointures
PG fonctionne de manière binaire:
* soit il trouve une ligne instantanément via un index (complexité en `O(log(n))` via un index B-tree)
* soit il parcourt toute la table avec un *Sequential scan* (seq scan)
Le seq scan (ou balayage séquentiel) est rapide et indécelable sur les petites tables (~ moins de 20 000 lignes), mais dévastateur sur de grands volumes
Quelques règles pour optimiser la lecture:
* tjrs utiliser des index ou des clés primaires dans les clauses `ON` (de même que dans le `WHERE`)
* pour optimiser les recherches sur plusieurs filtres et tri, l'ordre des colonnes est crucial: les colonnes servant au tri doivent figurer à la fin de l'index

Exemple de requête avec création d'index associé:
```sql
-- Requête classique de liste filtrée et triée :
SELECT *
FROM documents
WHERE organization_id = 'org_123'
  AND created_at >= NOW() - INTERVAL '1 day'
ORDER BY created_at DESC
LIMIT 50;

-- Index composé optimal associé :
CREATE INDEX CONCURRENTLY idx_documents_org_created
ON documents (organization_id, created_at DESC);
```

## Ecritures, migrations et pools de connexion
Chaque opération d'`UPDATE` ou `DELETE` pose un verrou sur la ligne impacté jusqu'à la fin de la transaction alors, il faut garder les transactions les plus courtes possibles (ne jamais effectuer d'appels à des services externes au milieu d'une transaction)
Concernant les migrations, conserver les migrations additives (ne pas supprimer directement les colonnes) et les exécuter dans des transactions.
La commande classique `CREATE INDEX` bloque toutes les écritures sur la table: il faut utiliser impérativement le mot clé `CONCURRENTLY`.
Il faut aussi faire attention aux modifications de contrainte (`ALTER TABLE ... ADD CONSTRAINT`). L'ajout d'une contrainte `CHECK` ou `FOREIGN KEY` sur une grande table scanne l'intégralité de la table sous verrou. Il faut privilégier l'option `NOT VALID` dans un premier temps, puis valider la contrainte avec `VALIDATE CONSTRAINT`.

Exemple de création d'index et ajout de contrainte sans blocage de la table:
```sql
-- Création d'index non-bloquante pour la production :
CREATE INDEX CONCURRENTLY idx_users_email ON users(email);

-- Ajout de contrainte sans bloquer la table :
ALTER TABLE documents 
ADD CONSTRAINT check_metadata_not_null 
CHECK (metadata IS NOT NULL) NOT VALID;

-- Validation asynchrone de la contrainte précédente
ALTER TABLE documents VALIDATE CONSTRAINT check_metadata_not_null;
```
Les connexions à PG peuvent coûter cher en mémoire et CPU: chaque connexion instancie un processus démon séparé consommant de la mémoire. Un pic soudain de requêtes créant des centaines de connexions éphémères peut effondrer la mémoire du serveur ou provoquer des deadlocks internes. Il faut privilégier l'usage d'un pooler externe comme `PgBouncer` ou à défaut, configurer un pool en mémoire dans l'app.

## Query planner, batching et autovacuum
Le planificateur de requêtes (query planner) choisit l'itinéraire d'exécution de la requête en se basant sur les statistiques de la table `pg_stats`. Si ces statistiques ne sont pas à jour (manque de requêtes `ANALYZE`), il peut prendre des décisions irrationnelles (préférer un seq scan au lieu d'un index).

Envoyer les insertions ligne par ligne génère un surcoût important au niveau des allers-retours réseau et de la validation du journal de transaction. Regrouper les requêtes en lots (batch) permet de multiplier le débit d'écriture par ~10.
Exemple d'insertion par batch:
```sql
-- Insertion groupée (Batch)
INSERT INTO metrics (sensor_id, value, recorded_at)
VALUES 
    (1, 23.5, NOW()),
    (2, 42.0, NOW()),
    (3, 11.8, NOW());
```
PostgreSQL utilise le modèle MVCC (Multi-version concurrency control). Lorsqu'une ligne est modifié par une transaction, la base de données masque la version précédente et écrit la nouvelle version ailleurs sur la page disque. La version précédente devient un tuple mort (dead tuple).

Source:
* [Article de blog de Hatchet](https://hatchet.run/blog/postgres-survival-guide)