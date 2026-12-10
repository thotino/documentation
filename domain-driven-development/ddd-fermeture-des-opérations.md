# DDD - FERMETURE DES OPERATIONS
En algèbre, un ensemble est dit __fermé__ sous une opération si l'application de cette opération à des éléments de l'ensemble produit systématiquement un résultat qui appartient à ce même ensemble. Par ex.: la somme et la multiplication d'entiers donne toujours un entier, mais pas la division. La fermeture garantit un système auto-contenu et cohérent. Elle offre:
* stabiité, structure et contrôle
* raisonnement prévisible et démonstrations plus simples

## Les objets de valeur (Value objects)
Les __value objects__ (définis par leurs valeurs et non par une identité) sont le terrain d'application naturel de la fermeture d'opérations.
**Avantages directs de la fermeture sur les value objects:**
* égalité par valeurs
* immutabilité et sécurité multithread
* encapsulation des invariants
* chaînage sécurisé

Ex.: 
```ts
class Money {
    amount: number;
    currency: string;
    constructor(amount: number, currency: string) {}
    add(other: Money) {
        if (currency != other.currency) {
            throw new InvalidOperationError("Cannot perform money operation in different currencies")
        }
        return new Money(amount + other.amount, currency)
    }

    subtract(other: Money) {
        if (currency != other.currency) {
            throw new InvalidOperationError("Cannot perform money operation in different currencies")
        }
        return new Money(amount - other.amount, currency)
    }
}
```

## Les entités (Entities)
Contrairement aux value objects, les __entities__ ne doivent généralement pas appliquer la fermeture dopérations. Les entités possèdent une identité propre (avec un identifiant), un cycle de vie (et une évolution au fil du temps), représentent un processus métier et génèrent des effets de bord.

La bonne approche de conception:
Les entités doivent être composées à partir d'objets de valeur fermés. L'entité régit l'état et orchestre les transitions. L'objet de valeur encapsule les invariants et garantit la fermeture des calculs arithmétiques.
Dès que possible, concevez des méthodes dont le type de retour est identique à celui de leurs arguments. Identifier et expliciter les fermetures dans le code renforce l'abstraction, garantit l'encapsulation et produit des architectures logicielles plus robustes, élégantes et faciles à maintenir.

## Patterns basées sur la fermeture des opérations
### Le pattern combinateur
Un combinateur est une fonction qui prend des éléments d'un type T et renvoie un nouvel élément du même type T. Le principe, c'est de définir des primitives de base, puis des combinateurs à partir de ces primitives pour construire des structures complexes.

```ts
type Validator<T> = (input: T) => boolean;

// Combinateurs (Fermeture : Validator + Validator -> Validator)
export const combine = {
  and: <T>(...validators: Validator<T>[]): Validator<T> => {
    return (input: T) => validators.every(v => v(input));
  },
  or: <T>(...validators: Validator<T>[]): Validator<T> => {
    return (input: T) => validators.some(v => v(input));
  }
};

// Utilisation :
type User = { age: number; email: string; isBanned: boolean };

const isAdult: Validator<User> = u => u.age >= 18;
const hasValidEmail: Validator<User> = u => u.email.includes('@');
const isNotBanned: Validator<User> = u => !u.isBanned;

// On compose les règles sans limite grâce à la fermeture
const isValidUser = combine.and(isAdult, hasValidEmail, isNotBanned);

console.log(isValidUser({ age: 20, email: "alex@test.com", isBanned: false })); // true
```
### Le pattern composite
En orienté objet, c'est l'équivalent structurel du combinateur. Il permet de traiter un groupe d'objets de la même manière qu'un objet individuel. Le principe, c'est qu'un objet composé et un objet simple implémentent la même interface. L'opération d'agrégation prend des composants de type T pour former un nuveau composant de type T. Le système est donc fermé sur l'interface parent.

```ts
interface FileSystemItem {
  getName(): string;
  getSize(): number;
}

class FileItem implements FileSystemItem {
  constructor(private name: string, private size: number) {}
  getName() { return this.name; }
  getSize() { return this.size; }
}

class Directory implements FileSystemItem {
  // Fermeture : le dossier contient des éléments du même type abstrait que lui-même
  private children: FileSystemItem[] = [];

  constructor(private name: string) {}

  getName() { return this.name; }

  // Permet d'ajouter des fichiers OU d'autres dossiers
  public add(item: FileSystemItem): Directory {
    this.children.push(item);
    return this;
  }

  public getSize(): number {
    return this.children.reduce((total, child) => total + child.getSize(), 0);
  }
}

// Utilisation :
const root = new Directory("root")
  .add(new FileItem("notes.txt", 100))
  .add(new Directory("images").add(new FileItem("photo.png", 500)));

console.log(root.getSize()); // 600
```
### Chaîne de responsabilités
Ce patron permet de passer une requête le long d'une chaîne de gestionnaires. Le principe, c'est que chaque maillon de la chaîne possède une référence vers le maillon suivant, du même type abstrait. La composition de deux gestionnaires de requêtes produit un nouveau gestionnaire de requêtes de type identique.
```ts
type HttpContext = { path: string; user?: string };
type NextFunction = () => Promise<void>;
type Middleware = (context: HttpContext, next: NextFunction) => Promise<void>;

// Combinateur de middlewares (Fermeture : Middleware[] -> Middleware)
function composeMiddlewares(middlewares: Middleware[]): Middleware {
  return async (context, next) => {
    let index = -1;
    const dispatch = async (i: number): Promise<void> => {
      if (i <= index) throw new Error("next() appelé plusieurs fois");
      index = i;
      const fn = middlewares[i] || next;
      if (fn) await fn(context, () => dispatch(i + 1));
    };
    await dispatch(0);
  };
}

// Exemples de middlewares
const logger: Middleware = async (ctx, next) => {
  console.log(`[LOG] Req: ${ctx.path}`);
  await next();
};

const auth: Middleware = async (ctx, next) => {
  ctx.user = "Alice";
  await next();
};

// La composition produit un nouveau Middleware
const pipeline = composeMiddlewares([logger, auth]);
```
### Le pattern spécification
Très utilisé en DDD, il permet de recompiler des règles métier sous forme booléenne. Une spécification évalue si un objet du domaine satisfait un critère.
```ts
interface Specification<T> {
  isSatisfiedBy(candidate: T): boolean;
  and(other: Specification<T>): Specification<T>;
}

abstract class BaseSpecification<T> implements Specification<T> {
  abstract isSatisfiedBy(candidate: T): boolean;

  // L'opération 'and' est fermée : Specification<T> -> Specification<T>
  public and(other: Specification<T>): Specification<T> {
    return new AndSpecification(this, other);
  }
}

class AndSpecification<T> extends BaseSpecification<T> {
  constructor(
    private left: Specification<T>,
    private right: Specification<T>
  ) {
    super();
  }

  isSatisfiedBy(candidate: T): boolean {
    return this.left.isSatisfiedBy(candidate) && this.right.isSatisfiedBy(candidate);
  }
}

// Spécification concrète
class MinAmountSpec extends BaseSpecification<{ amount: number }> {
  constructor(private min: number) { super(); }
  isSatisfiedBy(item: { amount: number }) { return item.amount >= this.min; }
}

class IsPremiumSpec extends BaseSpecification<{ isPremium: boolean }> {
  isSatisfiedBy(item: { isPremium: boolean }) { return item.isPremium; }
}

// Chaînage grâce à la fermeture :
const discountEligibility = new MinAmountSpec(100).and(new IsPremiumSpec());
```
### Le pattern décorateur
Le décorateur attache dynamiquement des responsabilités supplémentaires à un objet. Il implémente la même interface que l'objet qu'il enrobe, le résultat de la décoration reste du même type que l'objet initial. L'opération d'enrobage est fermée sur l'interface du composant. On peut empiler N décorateurs sans altérer le contrat de type.

```ts
// 1. L'Interface de base (Définition du type T)
interface DataWriter {
  write(data: string): void;
}

// 2. Le composant concret de base (La feuille / La cible initiale)
class FileWriter implements DataWriter {
  constructor(private filename: string) {}

  write(data: string): void {
    console.log(`[Fichier: ${this.filename}] Écriture physique : "${data}"`);
  }
}

// 3. Le Décorateur Abstrait
// Il est à la fois un DataWriter ET il contient un DataWriter (Fermeture)
abstract class DataWriterDecorator implements DataWriter {
  constructor(protected wrappee: DataWriter) {}

  write(data: string): void {
    this.wrappee.write(data);
  }
}

// 4. Décorateurs Concrets

// Décorateur A : Log de l'opération
class LoggingDecorator extends DataWriterDecorator {
  override write(data: string): void {
    console.log(`[LOG] Début de l'écriture (Taille : ${data.length} caractères)`);
    super.write(data);
  }
}

// Décorateur B : Chiffrement
class EncryptionDecorator extends DataWriterDecorator {
  override write(data: string): void {
    const encryptedData = this.encrypt(data);
    super.write(encryptedData);
  }

  private encrypt(data: string): string {
    // Chiffrement factice (inverse la chaîne)
    return data.split('').reverse().join('');
  }
}

// Décorateur C : Formatage / Enrobage
class HTMLDecorator extends DataWriterDecorator {
  override write(data: string): void {
    const htmlData = `<p>${data}</p>`;
    super.write(htmlData);
  }
}

const rawWriter = new FileWriter("document.txt");

// Empilement progressif :
// 1. On enveloppe dans le chiffrement
// 2. On enveloppe dans le formatage HTML
// 3. On enveloppe dans le logger
const secureWriter: DataWriter = new LoggingDecorator(
  new HTMLDecorator(
    new EncryptionDecorator(rawWriter)
  )
);

// Exécution de la chaîne
secureWriter.write("Bonjour Le Monde");
```
## Exemples d'objets de valeur et d'entités
### Dans le E-commerce
*Lobjet de valeur: l'adresse postale*
```ts
export class Address {
  constructor(
    public readonly street: string,
    public readonly city: string,
    public readonly zipCode: string
  ) {}

  // L'opération de normalisation retourne un nouvel Address (Fermeture)
  public toStandardFormat(): Address {
    return new Address(
      this.street.trim().toUpperCase(),
      this.city.trim().toUpperCase(),
      this.zipCode.trim()
    );
  }

  // Égalité par valeur
  public equals(other: Address): boolean {
    return (
      this.street === other.street &&
      this.city === other.city &&
      this.zipCode === other.zipCode
    );
  }
}
```
*L'entité: la commande*
```ts
export class Order {
  // L'état évolue sans retourner une nouvelle commande
  private status: 'Created' | 'Paid' | 'Shipped' = 'Created';

  constructor(
    public readonly id: string, // Identité unique
    public shippingAddress: Address // Contient un Value Object
  ) {}

  // Non-fermé : modifie l'instance courante sans renvoyer de nouvelle Order
  public ship(trackingNumber: string): void {
    if (this.status !== 'Paid') {
      throw new Error("Impossible d'expédier une commande non payée.");
    }
    this.status = 'Shipped';
  }
}
```

### La réservation de voyages et hôtellerie
*Objet de valeur: l'intervalle de dates*
```ts
export class DateRange {
  constructor(
    public readonly start: Date,
    public readonly end: Date
  ) {
    if (start >= end) {
      throw new Error("La date de début doit être antérieure à la date de fin.");
    }
  }

  // L'extension de la période retourne un NOUVEAU DateRange (Fermeture)
  public extendByDays(days: number): DateRange {
    const newEnd = new Date(this.end);
    newEnd.setDate(newEnd.getDate() + days);
    return new DateRange(this.start, newEnd);
  }

  // Intersection de plages temporelles (Fermeture)
  public intersect(other: DateRange): DateRange | null {
    const maxStart = this.start > other.start ? this.start : other.start;
    const minEnd = this.end < other.end ? this.end : other.end;

    if (maxStart >= minEnd) return null; // Pas de chevauchement
    return new DateRange(maxStart, minEnd);
  }
}
```
*L'entité: la chambre d'hôtel*

###

SOURCES:
* [Le post de blog de Denis Kyashif](https://deniskyashif.com/2025/12/18/closure-of-operations-in-domain-modeling/)