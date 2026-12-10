# DDD - LES EVENEMENTS D'INTEGRATION
Nous sommes dans un contexte avec deux Bounded Contexts autonomes:
* Un service `Ordering` pour l'ouverture de comptes, la création d'ordres et de transactions
* Un service `Compliance` pour la conformité, KYC, qui doit analysr les opérations.
Dans une architecture distribuée, chaque service a sa propre base de données, son propre langage métier et est déployé indépendamment. Ces deux services communiquent via un broker de messages asynchrone. Cela a pour avantages:
* le découplage temporel (??)
* la résistance aux pannes (??)
* traitement à son propre rythme
En revanche, de nouveaux défis font surface:
* absence de transaction distribuée
* risques de messages perdus, doublons ou désordonnés
Pour gérer ces nouveaux défis, on doit résoudre deux problèmes: **concevoir le contrat** et **le livrer de manière fiable**.

## Concevoir le contrat
### Ne pas publier le modèle de domaine
La première erreur consiste à publier le modèle de domaine du producteur. Vous avez une classe ou un type interne dans le code du service producteur (`Ordering`), et vous décidez de le sérialiser directement pour l'envoyer dans le broker de messages.

```typescript
// ❌ MAUVAIS : L'événement de domaine interne de "Ordering"
// Ne le publiez JAMAIS directement sur un bus externe !
export interface OrderPlacedDomainEvent {
  orderId: OrderId;               // Value Object interne (ex: class OrderId)
  customer: CustomerDetails;      // Fuite de données personnelles inutiles à la conformité
  items: Array<{
    productId: ProductId;         // Types fortement couplés à Ordering
    quantity: Quantity;
  }>;
  placedAt: Date;
}
```

Les risques:
* couplage fort: si une refacto a lieu dans le service producteur sur ses value objects ou son schéma de BDD, cela risque de casser le service consommateur
* fuite de données: vous exposez des champs dont le service consommateur n'a pas besoin

Le principe: Séparation des modèles
Un évènement de domaine est interne et évolue librement. Un évènement d'intégration est un contrat public stable. Il ne doit pas exposer l'implémentation interne du producteur ni ses dépendances.

```typescript
// ✅ BON : Événement d'intégration avec son enveloppe (Envelope)
export interface IntegrationEventEnvelope<T> {
  metadata: {
    type: string;
    version: number;
    messageId: string;           // ULID ou UUID v4/v7 pour le tracing et le deduplication
    occurredAt: string;          // Format ISO-8601 UTC
    orderEventSequence: number;  // Séquence par entité pour gérer le désordre
  };
  body: T;
}

export interface OrderReadyForCompliancePayload {
  orderId: string;               // Types primitifs et stables (string, number)
  items: Array<{
    productCode: string;
    quantity: number;
  }>;
}

export type OrderReadyForComplianceV1 = IntegrationEventEnvelope<OrderReadyForCompliancePayload>;
```

Notez la structure de l'enveloppe: elle sépare les métadonnées techniques (utiles au routage, au tracing et à la déduplication) du corps métier.


### Faits métier vs changements d'états internes
Le service consommateur ne doit pas repliquer la machine à états du producteur. Il faut par conséquent exprimer des faits métier explicites au lieu de fuiter des états internes dans le nm ou la structure de l'évènement (diff fait métier/état interne? comment je les distingue??).

```typescript
// ❌ MAUVAIS : Fuite d'état interne
export interface ComplianceStatusChanged {
  accountId: string;
  oldStatus: number; // Que veut dire 2 ?
  newStatus: number; // Que veut dire 5 ?
}

// ✅ BON : Fait métier explicite
export interface AccountSuspendedForSanctions {
  accountId: string;
  reasonCode: 'PEP_MATCH' | 'EMBARGO_COUNTRY';
  suspendedAt: string;
}
```
### Stratégies de transfert de données
_Question: que faire si le service consommateur a besoin de davantage de données? comment lui transmettre?_

* Event-carried state transfer: l'évènement contient toutes les données nécessaires (montant, devise, nom du commercant, géoloc, etc). Autonomie maximale du consommateur mais messages plus lourds

* Notification légère + callback: l'évènement prévient juste qu'il s'est passé quelque chose, avec le minimum d'infos. L'évènement contient uniquement des identifiants; le consommateur interroge l'api du producteur pour obtenir des détails. Idéal quand plusieurs consommateurs ont des besoins différents. En revanche, ça crée un couplage fort au runtime: si le producteur tombe, le consommateur ne peut pas traiter l'évènement.

* Réplique locale (read model): le consommateur écoute un flux d'évènements pour construire sa propre base de données. Le consommateur construit sa propre vue en se synchronisant sur les évènements publics, réduisant le couplage au moment de l'exécution (??). L'inconvénient, c'est qu'il faut gérer le décalage de réplication (eventual consistency).

## Livrer de manière fiable
Fiabilité de la livraison et idempotence car en systèmes distribués, la uestion n'est pas de savoir si le réseau va planter mais quand.
* **Transactional outbox**: pour répondre au problème du "dual write", sauvegarder l'entité et l'intention de publication dans la même transaction de base de données (Outbox Table) pour éviter la perte d'évènements en cas de crash avant l'envoi
```typescript
import { Client } from 'pg'; // Exemple PostgreSQL

async function placeOrderWithOutbox(client: Client, order: Order, integrationEvent: OrderReadyForComplianceV1) {
  try {
    await client.query('BEGIN');

    // 1. Sauvegarde du métier
    await client.query(
      'INSERT INTO orders (id, status, total) VALUES ($1, $2, $3)',
      [order.id, order.status, order.total]
    );

    // 2. Sauvegarde de l'intention d'envoi dans la table Outbox (Atomicité !)
    await client.query(
      `INSERT INTO outbox_messages (id, aggregate_type, aggregate_id, payload, status)
       VALUES ($1, $2, $3, $4, 'PENDING')`,
      [
        integrationEvent.metadata.messageId,
        'ORDER',
        order.id,
        JSON.stringify(integrationEvent)
      ]
    );

    await client.query('COMMIT');
  } catch (error) {
    await client.query('ROLLBACK');
    throw error;
  }
}
```

* **Traitement idempotent**: les messages peuvent arriver plusieurs fois au consommateur. La livraison étant de type "at-least-once", le consommateur doit dupliquer les messages à l'aide d'un `messageId` unique enregistré atomiquement avec la modification métier.

```typescript
async function processComplianceMessage(client: Client, event: OrderReadyForComplianceV1) {
  const { messageId } = event.metadata;

  try {
    await client.query('BEGIN');

    // 1. Vérification / Insertion atomique de l'ID de message
    const deduplicationCheck = await client.query(
      'INSERT INTO inbox_processed_messages (message_id) VALUES ($1) ON CONFLICT DO NOTHING',
      [messageId]
    );

    // Si aucune ligne insérée, le message a DÉJÀ été traité
    if (deduplicationCheck.rowCount === 0) {
      console.log(`Message ${messageId} déjà traité. Ignoré.`);
      await client.query('ROLLBACK');
      return;
    }

    // 2. Logique métier
    await client.query(
      'INSERT INTO compliance_checks (order_id, status) VALUES ($1, $2)',
      [event.body.orderId, 'PENDING_REVIEW']
    );

    await client.query('COMMIT');
  } catch (error) {
    await client.query('ROLLBACK');
    throw error;
  }
}
```

* **Appels externes et clé d'idempotence**: _Que se passe-t-il si le traitement du message implique d'appeler une API REST externe?_
pour les actions hors BDD, enregistrer la commande dans un outbox local (??) et transmettre une clé d'idempotence au prestataire tiers.

```typescript
async function processPaymentNotification(client: Client, event: OrderReadyForComplianceV1) {
  const { messageId } = event.metadata;

  await client.query('BEGIN');

  // 1. Vérification Inbox
  const check = await client.query(
    'INSERT INTO inbox_processed_messages (message_id) VALUES ($1) ON CONFLICT DO NOTHING',
    [messageId]
  );
  if (check.rowCount === 0) {
    await client.query('ROLLBACK');
    return;
  }

  // 2. Métier local
  await client.query('UPDATE orders SET status = $1 WHERE id = $2', ['PROCESSING', event.body.orderId]);

  // 3. On enregistre la COMMANDE d'appel externe dans une Outbox sortante !
  // On utilise le messageId comme clé d'idempotence pour Stripe
  await client.query(
    `INSERT INTO payment_commands (id, order_id, idempotency_key, status)
     VALUES ($1, $2, $3, 'PENDING')`,
    [crypto.randomUUID(), event.body.orderId, messageId]
  );

  await client.query('COMMIT');

  // 4. Un worker séparé effectue l'appel Stripe avec la clé :
  // await stripe.charges.create({ ... }, { idempotencyKey: messageId });
}
```

* **Gestion du séquencement**: Utiliser des clés de partitionnement sur le broker pour forcer les évènements d'une même transaction à passer par le même tuyau et un compteur de séquence pour ignorer les messages obsolètes arrivés après un message plus récent.

Quand faut-il utiliser un évènement et quand l'évènement n'est pas adapté??
Ne pas utiliser d'évènements asynchrones si:
* le producteur a besoin d'une réponse synchrone et immédiate pour continuer son traitement
* vous envoyez une commande ciblée à un destinataire unique
Autrement dit, utilisez les évènements si le producteur doit notifier plusieurs systèmes ou s'il n'a pas besoin d'attendre la réponse pour continuer sa vie.

Sources: 
* [Le post de blog de Denis Kyashif](https://deniskyashif.com/2026/08/29/crossing-boundaries-with-integration-events/)