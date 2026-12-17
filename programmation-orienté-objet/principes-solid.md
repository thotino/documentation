# Principes SOLID
Ce sont 5 principes de la conception orientée objet qui visent à produire un code flexible, maintenable et résistant au changement.
* S pour Single responsibility principle
* O pour Open/closed principle
* L pour Liskov substitution principle
* I pour Interface segragation Principle
* D pour Dependency inversion Principle

SOLID nous aide à structurer les classes et leurs relations pour que le code reste sain au fil du temps.

## Single responsibility principle
Chaque classe doit se concentrer sur une seule responsabilité. Une classe ne devrait avoir qu'une seule raison de changer, un seul axe d'amélioration. Si une classe porte trop de responsabilités, elle devrait être découpée en unités plus cohésives.

## Open/closed principle
Ouvert à l'extension et fermé à la modification.
On doit pouvoir ajouter de nouveaux comportements sans modifier le code existant. Les nouvelles fonctionnalités devraient s'ajouter par extension (nouvelles classes, nouvelles implémentations) plutôt que par modification du code existant. Pour gérer ou ajouter différentes fonctionnalités ou comportements, on définit une interface ou une classe abstraite, et chaque cas est géré par une classe concrète qui implémente cette interface. Le mécanisme clé pour cela est le polymorphisme. 

## Liskov Substitution Principle
Si la classe B hérite de la classe A, alors partout où l'on utilise un objet de la classe A, on doit pouvoir utiliser un objet de la classe B sans surprise. Les objets d'une classe fille doivent pouvoir remplacer les objets de la classe mère sans altérer le bon fonctionnement du programme.
Ça veut dire que l'héritage doit refléter une véritable question de substituabilité. Cette règle permet de déterminer si une relation d'héritage est ou non légitime.

## Interface segregation principle
Aucun client ne devrait être forcé de dépendre de méthodes qu'il n'utilise pas. 
Il vaut mieux plusieurs petites interfaces spécialisés qu'une grosse interface généraliste. Dans un code, une interface obèse force toutes les classes qui l'implémentent à fournir des méthodes dont elles n'ont pas besoin. Cela crée 2 problèmes:
* les classes sont polluées par des méthodes vides
* le couplage coûteux et inutile: en cas de changement de l'interface (ajout d'une nouvelle méthode publique), toutes les classes doivent être modifiés, même celles qui n'ont rien à voir avec cette nouvelle méthode.
Préférer plusieurs petites interfaces à une grosse interface monolithique rend le code plus flexible et plus facile à maintenir.

## Dependency inversion principle 
Ce principe de conception stipule que les modules de haut niveau ne doivent pas dépendre des modules de bas niveau. Ces deux modules doivent dépendre d'abstractions.
Au lieu qu'une classe dépende d'une implémentation concrète, elle devrait dépendre d'une interface ou d'une classe abstraite. On peut ainsi changer d'implémentation sans modifier le code client qui l'utilise.
C'est un principe très utilisé en clean architecture.

Sans inversion de dépendances, les modules de haut niveau (la logique applicative) dépendent des modules de bas niveau (la BDD, les apis externes). Cela pose 2 problèmes: 
* le couplage fort entre le code métier et le code infrastructurelle (ex.: la BDD) => le code métier est impossible à tester sans la BDD
* les modules de bas niveau sont assez volatils; si on change de BDD, on est obligé de modifier la logique métier

Avec l'inversion de dépendance, le code métier dépend d'une abstraction (interface ou classe abstraite) et l'implémentation concrète peut être injecté de l'extérieur. Le code métier ne sait pas quelle implémentation concrète est utilisée.

### Injection de dépendance
Pattern qui consiste à fournir à un objet ses dépendances plutôt que de les créer lors de son instanciation.
L'injection de dépendance est un pattern basé sur le principe de l'inversion de dépendance. La classe n'intervient pas, ni n'a aucune connaissance de la création et du cycle de vie des objets utilisés par son constructeur et ses variables d'instance. L'injection de dépendance permet de découpler les composants, améliore la testabilité et la flexibilité.
Ex. d'injection de dépendance
```typescript
export class CancelSeatReservationHandler {
    // Le constructeur utilises l'ID pour obtenir les dépendances à SeatRepository et EventDispatcher
    constructor(
        readonly seatRepository: SeatRepository,
        readonly eventDispatcher: EventDispatcher,
    ) {}
}
```
Ex. sans injection de dépendance
```typescript
export class CancelSeatReservationHandler {
    // Les instances de SeatRepository et EventDispatcher sont créés dans le constructeur de la classe
    constructor() {
        this.seatRepository = new SeatRepository();
        this.eventDispatcher = new EventDispatcher();
    }
}
```

Sources:
* [Cours univ strasbourg](https://l2s4p-poo2.pages.unistra.fr/oop-course/conception/solid)
