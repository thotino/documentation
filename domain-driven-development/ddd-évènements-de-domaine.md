# DDD - MODELISATION DES EVENEMENTS DE DOMAINE
Les évènements de domaine (_domain events_) permettent de séparer l'enregistrement d'un fait métier de ses multiples conséquences applicatives.

## Le problème du couplage
Dans une approche procédurale classique, une même fonction sauvegarde la donnée puis enchaîne immédiatement les appels aux services externes. Cela crée un couplage fort, nuit à la lisibilité des règles métier et pose des problèmes d'atomicité: si l'envoie d'e-mail échoue, la commande risque d'être annulée à tort ou repassée en double par l'utilisateur.
_Anti-pattern (procédural)_
```typescript
async function placeOrder(customerId: string, items: Item[]) {
  const order = await db.saveOrder(customerId, items);
  await mailer.sendConfirmation(order); // Couplage fort !
  await analytics.track(order);        // Un échec ici bloque tout l'appel
  await fulfillment.notify(order);
}
```

## Distinction: Commande vs Evènement de domaine
* **Commande**: exprime une intention (au présent). Elle s'adresse à un récepteur précis et peut être refusée (ex.: stock épuisé).
* **Evènement**: Consigne un fait immuable (au passé). Il s'est déjà produit et ne peut plus être refusé par ses recepteurs.

```typescript
// Interface d'un événement de domaine épuré (Lean Event)
export interface OrderPlacedEvent {
  readonly name: 'OrderPlaced';
  readonly orderId: string;
  readonly customerId: string;
  readonly itemIds: string[];
  readonly occurredAt: Date;
}
```

## Levée de l'évènement dans l'agrégat
L'évènement doit être généré là oû la règle métier est validée, directement au coeur de l'agrégat. L'agrégat applique les invariants, mets à jour son état interne, puis stocke l'évènement en mémoire.
```typescript
export class Order {
  private events: OrderPlacedEvent[] = [];

  private constructor(
    public readonly id: string, 
    public readonly customerId: string
  ) {}

  public static place(id: string, customerId: string, items: Item[]): Order {
    if (items.length === 0) {
      throw new Error("Une commande ne peut pas être vide.");
    }

    const order = new Order(id, customerId);

    // Enregistrement du fait métier
    order.events.push({
      name: 'OrderPlaced',
      orderId: id,
      customerId,
      itemIds: items.map(item => item.id),
      occurredAt: new Date()
    });

    return order;
  }

  public pullEvents(): OrderPlacedEvent[] {
    const recorded = [...this.events];
    this.events = []; // Vider la liste après récupération
    return recorded;
  }
}
```

## Traitement transactionnel et dispatching
L'agrégat ne distribue pas lui-même ses évènements. C'est la couche d'infrastructure qui sauvegarde l'état de l'agrégat en base de données puis extrait et dépèche les évènements aux gestionnaires (_handlers_).

```typescript
class OrderApplicationService {
  constructor(
    private orderRepo: OrderRepository,
    private eventDispatcher: EventDispatcher
  ) {}

  async handlePlaceOrder(command: { customerId: string; items: Item[] }) {
    const order = Order.place(crypto.randomUUID(), command.customerId, command.items);
    
    // 1. Transaction BDD principale (rend le fait durable)
    await this.orderRepo.save(order); 

    // 2. Récupération et distribution des événements
    const events = order.pullEvents();
    for (const event of events) {
      await this.eventDispatcher.dispatch(event);
    }
  }
}
```

## Réactions isolées via les handlers
Chaque conséquence métier est déplacée dans un gestionnaire indépendant. Si un handler échoue, il n'impacte pas la création de la commande et possède sa propre stratégie de réessai.

```typescript
export class SendConfirmationEmailHandler {
  async handle(event: OrderPlacedEvent): Promise<void> {
    await mailer.sendConfirmation(event.orderId, event.customerId);
  }
}

export class RecordAnalyticsHandler {
  async handle(event: OrderPlacedEvent): Promise<void> {
    await analytics.track("order_placed", { orderId: event.orderId });
  }
}
```

## Franchissement des frontières (agrégats & contextes)
* Entre agrégats (même domaine): pour réserver du stock suite à une commande, le handler de `OrderPlaced` charge l'agrégat `Inventory` et exécute sa méthode `reserve()`. Cela s'effectue dans une seçonde transaction: les deux agrégats sont en cohérence à terme (eventual consistency).
* Entre contextes délimités (bounded contexts): l'évènement interne du domaine est traduit en évènement d'intégration (`OrderReadyForFulfillment`) et diffusé via un bus de messages (Kafka, RabbitMQ). Le pattern _Transactional Outbox_ évite les pertes d'évènements en cas de panne réseau.

Ne crée pas d'évènements pour de simples mises à jour de variables ou requêtes SQL basiques. Seules les changements d'état ayant une réelle valeur d'information pour le métier doivent être modélisés.

## Illustrations
### dans la fintech
Dans une application de paiement, le traitement d'une conversion de devises illustre parfaitement ce pattern. Le coeur du métier consiste à valider les soldes, appliquer le taux de change et verrouiller la transaction.
**L'évènement de domaine (`CurrencyExchanged`)**
L'évènement capture les montants exacts et le taux au moment précis où la transaction est validée par le domaine.

```typescript
export interface CurrencyExchangedEvent {
  readonly name: 'CurrencyExchanged';
  readonly transactionId: string;
  readonly accountId: string;
  readonly sourceCurrency: 'EUR';
  readonly targetCurrency: 'USD';
  readonly sourceAmount: number; // ex: 1000.00
  readonly targetAmount: number; // ex: 1085.50
  readonly exchangeRate: number; // ex: 1.0855
  readonly executedAt: Date;
}
```

**Le dispatcher d'évènements**
Le rôle du dispatcher est d'enregistrer les écouteurs et de leur transmettre l'évènement de manière isolée.
```typescript
export interface EventHandler<T> {
  handle(event: T): Promise<void>;
}
export class EventDispatcher {
  private handlers: Map<string, EventHandler<any>[]> = new Map();

  public register<T>(eventName: string, handler: EventHandler<T>): void {
    if (!this.handlers.has(eventName)) {
      this.handlers.set(eventName, []);
    }
    this.handlers.get(eventName)!.push(handler);
  }

  public async dispatch(event: { name: string }): Promise<void> {
    const registeredHandlers = this.handlers.get(event.name) ?? [];

    for (const handler of registeredHandlers) {
      try {
        await handler.handle(event);
      } catch (error) {
        // L'échec d'un handler n'interrompt pas la boucle ni la transaction initiale
        console.error(`[Dispatcher Error] ${handler.constructor.name}:`, error);
      }
    }
  }
}
```
**L'agrégat `MultiCurrencyAccount`**
L'agrégat valide qu'il y a assez de fonds en EUR, applique le débit/crédit et émet le fait métier `CurrencyExchanged`.
```typescript
export class MultiCurrencyAccount {
  private events: CurrencyExchangedEvent[] = [];

  constructor(
    public readonly accountId: string,
    private balances: Map<string, number>
  ) {}

  public convertCurrency(
    transactionId: string,
    sourceCurrency: 'EUR',
    targetCurrency: 'USD',
    amount: number,
    appliedRate: number
  ): void {
    const currentSourceBalance = this.balances.get(sourceCurrency) ?? 0;

    // 1. Invariant métier : Solde suffisant ?
    if (currentSourceBalance < amount) {
      throw new Error("Solde insuffisant pour exécuter le change.");
    }

    // 2. Changement d'état local
    const convertedAmount = amount * appliedRate;
    this.balances.set(sourceCurrency, currentSourceBalance - amount);
    this.balances.set(targetCurrency, (this.balances.get(targetCurrency) ?? 0) + convertedAmount);

    // 3. Enregistrement du fait irréversible
    this.events.push({
      name: 'CurrencyExchanged',
      transactionId,
      accountId: this.accountId,
      sourceCurrency,
      targetCurrency,
      sourceAmount: amount,
      targetAmount: convertedAmount,
      exchangeRate: appliedRate,
      executedAt: new Date()
    });
  }

  public pullEvents(): CurrencyExchangedEvent[] {
    const recorded = [...this.events];
    this.events = [];
    return recorded;
  }
}
```
**Les conséquences indépendantes (Event handlers)**
Grâce aux évènements de domaine, chaque service réagit sans bloquer l'opération principale.
```typescript
// Handler 1 : Compliance & Réglementation (AML / TRACFIN)
export class AmlComplianceHandler implements EventHandler<CurrencyExchangedEvent> {
  async handle(event: CurrencyExchangedEvent): Promise<void> {
    if (event.sourceAmount >= 10000) {
      await amlService.flagForReview({
        accountId: event.accountId,
        amountEUR: event.sourceAmount,
        reason: "Seuil réglementaire de conversion dépassé"
      });
    }
  }
}

// Handler 2 : Trésorerie (Couverture du risque de change / FX Hedging)
export class TreasuryHedgingHandler implements EventHandler<CurrencyExchangedEvent> {
  async handle(event: CurrencyExchangedEvent): Promise<void> {
    // Informe la salle des marchés de couvrir l'exposition EUR/USD globale
    await treasuryProvider.addExposition({
      pair: `${event.sourceCurrency}_${event.targetCurrency}`,
      volume: event.sourceAmount
    });
  }
}

// Handler 3 : Notification Push au client
export class PushNotificationHandler implements EventHandler<CurrencyExchangedEvent> {
  async handle(event: CurrencyExchangedEvent): Promise<void> {
    await notificationService.sendPush(
      event.accountId,
      `Conversion réussie : ${event.sourceAmount} EUR ➔ ${event.targetAmount} USD`
    );
  }
}
```
**Le service d'application (use case)**
C'est lui qui orchestre la récupération de la donnée, l'appel à l'agrégat, la persistance en base de données, puis la distribution des évènements.
```typescript
export interface AccountRepository {
  findById(accountId: string): Promise<MultiCurrencyAccount | null>;
  save(account: MultiCurrencyAccount): Promise<void>;
}

export interface RateProvider {
  getRate(from: string, to: string): Promise<number>;
}

export class ConvertCurrencyUseCase {
  constructor(
    private accountRepo: AccountRepository,
    private rateProvider: RateProvider,
    private eventDispatcher: EventDispatcher
  ) {}

  async execute(command: {
    accountId: string;
    sourceCurrency: 'EUR';
    targetCurrency: 'USD';
    amount: number;
  }): Promise<void> {
    // 1. Chargement de l'agrégat
    const account = await this.accountRepo.findById(command.accountId);
    if (!account) throw new Error("Compte non trouvé.");

    // 2. Récupération du taux de change externe
    const rate = await this.rateProvider.getRate(command.sourceCurrency, command.targetCurrency);

    // 3. Exécution de la logique métier (modifie le modèle et génère l'événement)
    const transactionId = crypto.randomUUID();
    account.convertCurrency(
      transactionId,
      command.sourceCurrency,
      command.targetCurrency,
      command.amount,
      rate
    );

    // 4. Persistence de l'état (Transaction BDD locale)
    await this.accountRepo.save(account);

    // 5. Extraction et dépêche des événements aux handlers
    const events = account.pullEvents();
    for (const event of events) {
      await this.eventDispatcher.dispatch(event);
    }
  }
}
```
**Assemblage et exécution**
Voici comment l'ensemble s'instancie et s'exécute dans l'application:

```typescript
// 1. Configuration du Dispatcher
const dispatcher = new EventDispatcher();
dispatcher.register('CurrencyExchanged', new AmlComplianceHandler());
dispatcher.register('CurrencyExchanged', new TreasuryHedgingHandler());
dispatcher.register('CurrencyExchanged', new PushNotificationHandler());

// 2. Instanciation du Service d'Application
const useCase = new ConvertCurrencyUseCase(
  accountRepositoryMock,
  rateProviderMock,
  dispatcher
);

// 3. Appel du UseCase (ex: depuis un contrôleur d'API Express/Fastify)
await useCase.execute({
  accountId: "acc_usr_8839",
  sourceCurrency: "EUR",
  targetCurrency: "USD",
  amount: 12000
});
```

SOURCES:
* [Le post de blog de Denis Kyashif](https://deniskyashif.com/2026/07/25/modeling-facts-and-reactions-with-domain-events/)