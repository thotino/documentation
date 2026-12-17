# Principes GRASP
Ces principes répondent à la question: À quelle classe doit-on attribuer une responsabilité donnée? Ces principes servent de guide pour répartir correctement les responsabilités entre les classes.
L'objectif est de concevoir des applications:
* plus faciles à maintenir, tester et faire évoluer
* moins dépendantes les unes des autres
* dont les classes ont des responsabilités clairement définies
## Présentation des principes

### Expert en information
La classe qui possède les données doit être celle qui effectue les calculs associés. Cela permet de respecter l'encapsulation et d'éviter de disperser la logique métier.

Ne pas récupérer les données d'une classe pour effectuer ailleurs les calculs qui devrait lui appartenir.

Exemple d'une app bancaire qui doit calcuer le solde disponible d'un compte.
```ts
// Connaît son montant et son type
class Transaction {
  constructor(
    public readonly amount: number,
    public readonly type: "CREDIT" | "DEBIT"
  ) {}

  getSignedAmount(): number {
    return this.type === "CREDIT"
      ? this.amount
      : -this.amount;
  }
}
// Connaît ses transactions, calcule son solde
class BankAccount {
  private transactions: Transaction[] = [];

  addTransaction(transaction: Transaction): void {
    this.transactions.push(transaction);
  }

  getBalance(): number {
    return this.transactions.reduce(
      (balance, transaction) =>
        balance + transaction.getSignedAmount(),
      0
    );
  }
}

const account = new BankAccount();

account.addTransaction(
  new Transaction(1000, "CREDIT")
);

account.addTransaction(
  new Transaction(250, "DEBIT")
);

console.log(account.getBalance()); // 750
```

### Créateur
La classe qui gère ou contient un objet est généralement bien pacée pour le créer.

Confier la création d'un objet à la classe qui possède une relation naturelle avec cet objet.

Exemple d'un compte bancaire contenant plusieurs transactions
```ts
class Transaction {
  constructor(
    public readonly amount: number,
    public readonly type: "CREDIT" | "DEBIT",
    public readonly date: Date
  ) {}
}

// contient les transactions, connaît les infos nécessaires à leur création, contrôle leur ajout
class BankAccount {
  private transactions: Transaction[] = [];

  deposit(amount: number): void {
    const transaction = new Transaction(
      amount,
      "CREDIT",
      new Date()
    );

    this.transactions.push(transaction);
  }

  withdraw(amount: number): void {
    const transaction = new Transaction(
      amount,
      "DEBIT",
      new Date()
    );

    this.transactions.push(transaction);
  }
}

const account = new BankAccount();

account.deposit(500);
account.withdraw(100);

```

### Faible couplage
Le couplage représente le niveau de dépendance entre les classes. Un faible couplage signifie qu'une classe dépend du moins possible des autres classes. L'objectif est de pouvoir modifier une classe sans devoir modifier de nombreuses autres classes.

Minimiser les dépendances directes entre les classes pour faciliter leur évolution et leurs tests.

Exemple d'un système de paiement qui doit envoyer une notification après chaque virement.
```ts
class BankAccount {
  transfer(amount: number): void {
    console.log(`Virement de ${amount} € effectué`);
  }
}

class NotificationService {
  send(message: string): void {
    console.log("Notification :", message);
  }
}

class TransferService {
  constructor(
    private notificationService: NotificationService
  ) {}

  executeTransfer(account: BankAccount, amount: number): void {
    account.transfer(amount);

    this.notificationService.send(
      `Virement de ${amount} € effectué`
    );
  }
}
```

### Forte cohésion
Une classe doit faire une chose, et la faire correctement. Une classe fortement cohésive possède un objectif clair et des responsabilités qui contribuent toutes à cet objectif. Une classe qui fait trop de choses est difficile à maintenir, à tester et à faire évoluer.

Exemple d'une app bancaire avec gestion des comptes, virements, calculs de frais, notifications et sauvegardes en BDD:
```ts
// Gestion des comptes
class AccountService {
  createAccount(): void {}
  calculateBalance(): void {}
}

// Gestion des virements
class TransferService {
  executeTransfer(): void {}
}

// Calcul des frais
class FeeCalculator {
  calculateFees(amount: number): number {
    return amount * 0.01;
  }
}

// Envoie des notifs
class NotificationService {
  sendEmail(message: string): void {}
}

// Persistance des données
class AccountRepository {
  save(): void {}
}
```

### Contrôleur
Le contrôleur orchestre, les objets métier exécutent.
Le contrôleur coordonne les opérations, mais ne doit pas devenir une classe qui contient toute la logique métier.

Exemple pour un contrôleur qui gère les opérations nécessaires pour effectuer un virement bancaire:
```ts
class BankAccount {
  constructor(
    public balance: number
  ) {}

  debit(amount: number): void {
    if (this.balance < amount) {
      throw new Error("Solde insuffisant");
    }

    this.balance -= amount;
  }

  credit(amount: number): void {
    this.balance += amount;
  }
}

class TransferRepository {
  save(amount: number): void {
    console.log("Virement enregistré :", amount);
  }
}

// reçoit la demande de virement,
// coordonne les différentes étapes
// délègue les opérations aux objets concernés
// ne contient pas les règles métier de calcul de solde
class TransferController {
  constructor(
    private repository: TransferRepository
  ) {}

  execute(
    sender: BankAccount,
    receiver: BankAccount,
    amount: number
  ): void {
    sender.debit(amount);
    receiver.credit(amount);

    this.repository.save(amount);
  }
}

const sender = new BankAccount(1000);
const receiver = new BankAccount(500);

const controller = new TransferController(
  new TransferRepository()
);

controller.execute(sender, receiver, 200);

console.log(sender.balance);   // 800
console.log(receiver.balance); // 700
```

### Polymorphisme
Lorsque le comportement d'un objet dépend de son type, il faut privilégier le polymorphisme plutôt qu'une succession de `if/else` ou de `switch`. Cela permet d'ajouter de nouveaux comportements sans modifier le code existant.

Lorsque plusieurs objets réalisent une même opération de façons différentes, utiliser une interface et le polymorphisme plutôt qu'une succession de conditions.

Exemple d'une plateforme de paiement qui accepte plusieurs moyens de paiement (CB, virement, Paypal):

```ts
interface PaymentMethod {
  pay(amount: number): void;
}

// Chaque moyen de paiement implémente le comportement `pay()` à sa manière.
class CardPayment implements PaymentMethod {
  pay(amount: number): void {
    console.log("Paiement par carte :", amount);
  }
}

class PayPalPayment implements PaymentMethod {
  pay(amount: number): void {
    console.log("Paiement PayPal :", amount);
  }
}

class BankTransferPayment implements PaymentMethod {
  pay(amount: number): void {
    console.log("Virement bancaire :", amount);
  }
}

// Le service de paiement n'a pas besoin de connaître les détails de chaque moyen de paiement.
class PaymentService {
  constructor(
    private paymentMethod: PaymentMethod
  ) {}

  execute(amount: number): void {
    this.paymentMethod.pay(amount);
  }
}

const cardPaymentService = new PaymentService(
  new CardPayment()
);

cardPaymentService.execute(150);

const paypalPaymentService = new PaymentService(
  new PayPalPayment()
);

paypalPaymentService.execute(150);
``` 

### Fabrication pure
On parle de fabrication pure quand une classe est créée uniquement pour répondre à un besoin de conception logicielle; cette classe n'existe pas directement dans le domaine métier mais elle permet de préserver la cohésion et de réduire le couplage.

Lorsqu'aucune classe métier n'est adaptée à une responsabilité technique, créer une classe spécialisée.

Exemple d'une app bancaire qui doit enregistrer les comptes dans une BDD.
```ts
class BankAccount {
  constructor(
    public readonly id: string,
    public balance: number
  ) {}
}

// Fabrication pure
// Cette classe n'est pas une entité du domaine bancaire
// Elle sert à gérer la persistance, isoler les accès à la BDD, éviter de mélanger logique métier et logique technique
class BankAccountRepository {
  save(account: BankAccount): void {
    console.log("Compte sauvegardé :", account.id);
  }

  findById(id: string): BankAccount | undefined {
    console.log("Recherche du compte :", id);

    return undefined;
  }
}

const account = new BankAccount("ACC-001", 1500);

const repository = new BankAccountRepository();

repository.save(account);
```

### Indirection
L'indirection consiste à introduire une classe intermédiaire entre deux classes qui seraient autrement directement dépendantes. Cette classe intermédiaire joue alors un rôle de médiateur. L'objectif étant de réduire le couplage entre les deux classes initiales.

Introduire un intermédiaire lorsqu'une dépendance directe devient probématique.

Exemple d'une plateforme fintech qui utilise une API externe pour récupérer les taux de change.
```ts
interface ExchangeRateProvider {
  getRate(from: string, to: string): number;
}

class ExchangeRateAPI implements ExchangeRateProvider {
  getRate(from: string, to: string): number {
    console.log("Appel fournisseur A");

    return 0.92;
  }
}

// Intermédiaire
class ExchangeRateService {
  constructor(
    private provider: ExchangeRateProvider
  ) {}

  getRate(from: string, to: string): number {
    return this.provider.getRate(from, to);
  }
}

class CurrencyConverter {
  constructor(
    private exchangeRateService: ExchangeRateService
  ) {}

  convert(amount: number): number {
    const rate = this.exchangeRateService.getRate(
      "EUR",
      "USD"
    );

    return amount * rate;
  }
}

const provider = new ExchangeRateAPI();

const exchangeService = new ExchangeRateService(provider);

const converter = new CurrencyConverter(exchangeService);

console.log(converter.convert(100)); // 92

```

### Protection contre les variations
Il faut isoler les parties instables du système derrière des abstractions stables.

Identifier les éléments susceptibles d'évoluer et protéger l'app avec des interfaces et des abstractions.

Exemple d'une plateforme qui utilise plusieurs fournisseurs de paiement

```ts
interface PaymentProvider {
  processPayment(amount: number): Promise<boolean>;
}

class StripeProvider implements PaymentProvider {
  async processPayment(amount: number): Promise<boolean> {
    console.log("Paiement Stripe :", amount);

    return true;
  }
}

class AdyenProvider implements PaymentProvider {
  async processPayment(amount: number): Promise<boolean> {
    console.log("Paiement Adyen :", amount);

    return true;
  }
}

class PaymentService {
  constructor(
    private provider: PaymentProvider
  ) {}

  async pay(amount: number): Promise<boolean> {
    return this.provider.processPayment(amount);
  }
}

// Paiement avec Stripe
const provider = new StripeProvider();

const paymentService = new PaymentService(provider);

await paymentService.pay(250);

// Paiement avec Adyen
const provider = new AdyenProvider();

const paymentService = new PaymentService(provider);

await paymentService.pay(250);
```

## Choisir le bon principe

| Situation rencontrée | Principe GRASP |
|---|---|
| Une classe récupère les données d'une autre pour effectuer un calcul. | Information Expert |
| Une classe crée des objets qu'elle contient. | Creator |
| Une classe dépend directement de trop nombreuses classes. | Low Coupling |
| Une classe gère les comptes, les paiements et les notifications. | High Cohesion |
| L'interface utilisateur contient toute la logique d'un virement. | Controller |
| Un `switch` permet de distinguer plusieurs types de paiement. | Polymorphism |
| Une classe métier gère directement les accès SQL. | Pure Fabrication |
| Deux classes communiquent directement alors qu'un intermédiaire serait préférable. | Indirection |
| Le changement de fournisseur de paiement impose de modifier plusieurs classes. | Protected Variations |

Sources: 
* [Cours univ strasbourg](https://l2s4p-poo2.pages.unistra.fr/oop-course/conception/grasp)