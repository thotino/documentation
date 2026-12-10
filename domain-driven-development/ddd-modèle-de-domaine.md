# DDD - Le modèle de domaine

**Le modèle anémique** - l'architecture sépare nettement les données de la logique:

- Entités (POCOs): simples structures de données dotées de propriétés publiques mutables, sans aucun comportement métier
- Services: ils concentrent toute la logique (une methode par cas d'usage)
  Les limitations sont:
- Duplication des règles: les contrôles transverses doivent être réécrits dans chaque service.
- Risque de corruption: n'importe quel code peut muter directement l'état des entités de l'extérieur.

```ts
// Entité de données pure (sans comportement, tout est modifiable)
export interface BankAccount {
  id: number;
  currency: string;
  balance: number;
  isFrozen: boolean;
}

// Service lourd contenant toute la logique métier
export class TransferService {
  public transfer(fromId: number, toId: number, amount: number): void {
    const from = this.accountsRepo.getById(fromId);
    const to = this.accountsRepo.getById(toId);

    // Règle métier dupliquée dans les services
    if (from.isFrozen || to.isFrozen) {
      throw new Error("Frozen accounts cannot transact.");
    }

    if (from.balance < amount) {
      throw new Error("Error: Insufficient funds.");
    }

    // Mutation directe et risquée de l'état
    from.balance -= amount;
    to.balance += amount;
  }
}
```

**Le modèle de domaine** - Le modèle encapsule les données et le comportement au sein des mêmes objets pour garantir la protection des invariants.

- objets de valeur: immuables, ils regroupent des données liées et leurs règles inhérentes.
- entités riches: elles protègent leur état interne et exposent des méthodes explicites pour modifier cet état
- services d'application: ils deviennent de simples orchestrateurs ultra-légers

```ts
// Objet de valeur immuable et responsable de sa validation
export class Money {
  constructor(
    public readonly amount: number,
    public readonly currency: string,
  ) {
    if (amount < 0) throw new Error("Amount cannot be negative.");
  }
  public subtract(other: Money): Money {
    if (other.amount > this.amount) throw new Error("Insufficient funds.");
    return new Money(this.amount - other.amount, this.currency);
  }
}

// Entité riche protégeant ses invariants
export class BankAccount {
  private _balance: Money;
  private _isFrozen: boolean = false;

  public withdraw(money: Money): void {
    if (this._isFrozen) throw new Error("Frozen accounts cannot send money.");
    this._balance = this._balance.subtract(money); // Le domaine gère son état
  }
}

// Service d'application pur (orchestration)
export class TransferMoneyHandler {
  public handle(fromId: AccountId, toId: AccountId, money: Money): void {
    const from = this.accountsRepo.getById(fromId);
    const to = this.accountsRepo.getById(toId);
    from.withdraw(money); // Délégation au domaine
    to.deposit(money);
  }
}
```

**Architecture et inversion des dépendances** - Le modèle de domaine est idéal pour les règles complexes, à fort impact métier et fréquemment modifiées

Sources:

- [Le post de blog de Denis Kyashif](https://deniskyashif.com/2026/04/14/the-domain-model-pattern-in-practice/)
