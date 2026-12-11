# CLEAN ARCHITECTURE
La clean architecture repose sur un principe absolu: la règle de la dépendance. Les dépendances du code doivent tjrs pointer vers l'intérieur. Le coeur de l'app (les règles métier) ne doit jamais connaître les détails techniques (BDDs, framework web).
### **les 4 couches**
* **Domaine(entities)**: contient le coeur métier pur. Cette couche ne contient aucune dépendance externe (ni ORM, ni framework)
* **Application(use cases)**: contient la logique d'application spécifique. Elle orchestre le flux de données vers et depuis les entités. Elle définit également des interfaces pour interagir avec le monde extérieur sans dépendre d'outils précis.
* **Adaptateurs d'interface**: convertit les données du format pratique pour la BDD ou le web vers le format interne utilisé par les use cases et entités.
* **Infrastructure**: la couche la plus externe, constituée de détails techniques volatils et d'outils tiers.

### **les avantages principaux**
* Testabilité accrue: il est facile de rédiger des tests unitaires ciblés sans dépendre de l'infra
* Maintenabilité simplifiée: les modifications d'une couche n'impactent pas les autres
* Développement durable: le code est modulaire et facilement réutilisable
* Déploiement sécurisée: l'indépendance des couches permet d'intégrer des mises à jour de manière souple.

### **les étapes de mise en oeuvre**
* Définir les entités pour sanctuariser les règles métier
* Créer les cas d'usage pour dicter la logique de l'app
* Implémenter les adaptateurs d'interface pour assurer la traduction des données
* Ajouter l'infrastructure en gardant les aspects techniques (frameworks, BDDs), isolés et remplaçables
* Structurer le projet en respectant la hiérarchie des couches
* Appliquer les principes de testabilité à chaque niveau
* Évaluer et adapter régulièrement l'architecture face aux nouveaux besoins

### **Exemple d'implémentation**
* Entité
```ts
// Aucune importation de framework ou de base de données
export class Order {
  constructor(
    public readonly id: string,
    public readonly items: Array<{ price: number; quantity: number }>,
    private status: 'PENDING' | 'PAID' = 'PENDING'
  ) {
    if (items.length === 0) {
      throw new Error("Une commande doit contenir au moins un article.");
    }
  }

  public calculateTotal(): number {
    return this.items.reduce((sum, item) => sum + item.price * item.quantity, 0);
  }
}
```

* Application
```ts
// Interface définissant le contrat de stockage (Port)
export interface OrderRepository {
  save(order: Order): Promise<void>;
}

export class CreateOrderUseCase {
  // Inversion de dépendance : on injecte l'interface, pas une implémentation SQL
  constructor(private orderRepository: OrderRepository) {}

  async execute(items: Array<{ price: number; quantity: number }>): Promise<Order> {
    const order = new Order(Crypto.randomUUID(), items);
    await this.orderRepository.save(order);
    return order;
  }
}
```

* Adaptateur 
```ts
import { OrderRepository } from './CreateOrderUseCase';
import { Order } from './Order';
import { DatabaseClient } from 'some-orm-library'; // La dépendance technique est limitée ici

export class SqlOrderRepository implements OrderRepository {
  constructor(private db: DatabaseClient) {}

  async save(order: Order): Promise<void> {
    // Conversion de l'entité métier vers la structure SQL
    await this.db.query(
      'INSERT INTO orders (id, total) VALUES ($1, $2)',
      [order.id, order.calculateTotal()]
    );
  }
}
```

**Clean architecture vs DDD**
Le DDD indique comment modéliser le coeur métier tandis que la clean architecture indique comment isoler ce coeur.
**L'inversion de dépendance**
L'inversion de dépendance énonce 2 règles fondamentales:
* les modules de haut niveau (logique métier, use case) ne doivent pas dépendre des modules de bas niveau (MySQL, SDK, API REST). Tous deux doivent dépendre d'abstractions.
* les abstractions ne doivent pas dépendre des détails. Ce sont les détails qui doivent dépendre des abstractions.
Ex. concret:
* _sans inversion de dépendance_: `CreateOrderUserCase` (haut niveau) importe et instancie directement `MySQLDatabase` (bas niveau). Si on change de BDD, on doit réécrire la logique métier.
* _avec inversion de dépendance_: `CreateOrderUserCase` définit et dépend d'une interface `OrderRepository`. Dans le module infrastructure, `SqlOrderRepository` implémente cette interface. Le sens de la dépendance du code est inversé par rapport au sens d'exécution. 

SOURCES:
* [Clean architecture](https://eleven-labs.com/blog/clean-architecture/)