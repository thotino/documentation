# MODELE TRANSACTIONAL OUTBOX
Le problème fondamental que résout ce pattern est celui de la "double écriture" (dual-write problem). Dans une architecture distribuée, si un service écrit dans sa base de données puis envoie un message à un broker (comme Kafka ou RabbitMQ), l'une des deux opérations peut échouer (crash réseau, redémarrage du service), laissant le système dans un état incohérent.

### **Fonctionnement détaillé**
* La transaction locale: le service ouvre une transaction en BDD. Elle insère ou met à jour ses données métier et insère un enregistrement représentant l'évènement dans une table dédiée (l'`outbox`). La transaction est validé. Soit les deux sont sauvegardés, soit aucun ne l'est.
* Le relais: un process asynchrone lit la table `outbox` et publie les messages vers le broker. Un script effectue un `SELECT` régulier sur la table `outbox` pour trouver les messages non envoyés, les envoie au broker, puis les marque comme "traités" ou les supprime.

### **Contrainte majeur côté consommateur**
Le relais garantit une livraison de type "at-least-once". S'il plante juste après avoir envoyé le message mais avant d'avoir mis à jour la BDD, il renverra le message au démarrage. Les consommateurs doivent donc être idempotents.

Ce pattern est indispensable dès lors que l'on a besoin d'une garantie absolue de cohérence éventuelle entre la BDD et les autres systèmes.

### **Exemple d'implémentation**
* le schéma PostgreSQL
```SQL
-- Table métier
CREATE TABLE users (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);

-- Table Outbox
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    aggregate_type VARCHAR(255) NOT NULL, -- ex: 'User'
    aggregate_id UUID NOT NULL,
    event_type VARCHAR(255) NOT NULL,     -- ex: 'UserCreated'
    payload JSONB NOT NULL,               -- Les données de l'événement
    status VARCHAR(50) DEFAULT 'PENDING', -- PENDING ou PROCESSED
    created_at TIMESTAMP DEFAULT NOW()
);
```

* Le service métier
```ts
import { Client } from 'pg';
import { v4 as uuidv4 } from 'uuid';

async function createUser(name: string, email: string) {
    const client = new Client({ connectionString: 'postgres://user:pass@localhost:5432/mydb' });
    await client.connect();

    const userId = uuidv4();
    const eventId = uuidv4();
    const eventPayload = { id: userId, name, email };

    try {
        // 1. Début de la transaction
        await client.query('BEGIN');

        // 2. Insertion métier (L'entité)
        await client.query(
            'INSERT INTO users (id, name, email) VALUES ($1, $2, $3)',
            [userId, name, email]
        );

        // 3. Insertion de l'événement dans la boîte d'envoi
        await client.query(
            `INSERT INTO outbox_events (id, aggregate_type, aggregate_id, event_type, payload) 
             VALUES ($1, $2, $3, $4, $5)`,
            [eventId, 'User', userId, 'UserCreated', JSON.stringify(eventPayload)]
        );

        // 4. Validation (Tout est sauvegardé atomiquement)
        await client.query('COMMIT');
        console.log('Utilisateur et événement sauvegardés en base.');

    } catch (error) {
        // En cas d'erreur, RIEN n'est sauvegardé
        await client.query('ROLLBACK');
        console.error('Erreur lors de la création, transaction annulée.', error);
    } finally {
        await client.end();
    }
}
```

* le relais
```ts
import { Client } from 'pg';
import { Kafka } from 'kafkajs';

const kafka = new Kafka({ clientId: 'outbox-relay', brokers: ['localhost:9092'] });
const producer = kafka.producer();

async function startOutboxRelay() {
    const client = new Client({ connectionString: 'postgres://user:pass@localhost:5432/mydb' });
    await client.connect();
    await producer.connect();

    // Boucle de polling (exécutée toutes les 5 secondes)
    setInterval(async () => {
        try {
            // Début d'une transaction pour le relay (verrouillage)
            await client.query('BEGIN');

            // Récupère les événements en attente et les verrouille (FOR UPDATE SKIP LOCKED)
            // Cela empêche d'autres instances du relais de traiter les mêmes messages
            const { rows } = await client.query(
                `SELECT * FROM outbox_events 
                 WHERE status = 'PENDING' 
                 ORDER BY created_at ASC 
                 FOR UPDATE SKIP LOCKED LIMIT 10`
            );

            if (rows.length > 0) {
                for (const row of rows) {
                    // Envoi du message à Kafka
                    await producer.send({
                        topic: 'user-events',
                        messages: [
                            { 
                                key: row.aggregate_id, // Garantit l'ordre pour un même utilisateur
                                value: JSON.stringify({
                                    eventId: row.id,
                                    type: row.event_type,
                                    data: row.payload
                                }) 
                            }
                        ],
                    });

                    // Marquer comme traité
                    await client.query(
                        `UPDATE outbox_events SET status = 'PROCESSED' WHERE id = $1`,
                        [row.id]
                    );
                    console.log(`Événement ${row.event_type} publié et mis à jour.`);
                }
            }
            
            await client.query('COMMIT');
        } catch (error) {
            await client.query('ROLLBACK');
            console.error('Erreur dans le relais Outbox', error);
        }
    }, 5000); // Polling toutes les 5 secondes
}

startOutboxRelay();
```
