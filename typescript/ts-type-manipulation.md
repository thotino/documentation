# Type manipulation

## Generics
L'objectif des génériques, c'est de créer des composants (fonctions, classes) flexibles et réutilisables capables de fonctionner avec une multitude de types.
Les génériques capturent et conservent l'information du type en entrée et en sortie grâce aux variables de type.

```ts
// Avec générique (le type d'entrée est garanti en sortie)
function identity<Type>(arg: Type): Type { return arg; }

// Inférence : TypeScript déduit que "Type" est de type "string"
let output = identity("myString");
```
### Fonctions & Interfaces
Les paramètres de type peuvent être intégrés à une interface pour être partagés par tous ses membres.

```ts
interface GenericIdentityFn<Type> {
    (arg: Type): Type;
};
let myIdentity: GenericIdentityFn<number> = identity;
```
### Classes
Les membres statiques ne peuvent pas utiliser les génériques.

### Restriction des types
Le mot-clé `extends` permet de restreindre un générique pour qu'il n'accepte que les types possédant des propriétés spécifiques.

```ts
interface Lengthwise {
  length: number;
}

// Le type passé DOIT avoir une propriété 'length'
function loggingIdentity<Type extends Lengthwise>(arg: Type): Type {
  console.log(arg.length);
  return arg;
}

loggingIdentity({ length: 10, value: 3 }); // Valide
// loggingIdentity(3); // Erreur : un nombre n'a pas de propriété .length
``` 
### Contraintes croisées
Un paramètre de type peut être contraint par un autre paramètre (ex. garantir qu'une clé appartient bien à un objet).
```ts
function getProperty<Type, Key extends keyof Type>(obj: Type, key: Key) {
  return obj[key];
}

let x = { a: 1, b: 2 };
getProperty(x, "a"); // Valide
// getProperty(x, "m"); // Erreur : "m" n'est pas une clé de l'objet "x"
```

## L'opérateur de type `keyof`
Cet opérateur prend un type objet et génère une union de littéraux (de type chaîne de caractères ou nombre) qui correspond aux clés de cet objet. L'opérateur `keyof` est un incontournable dès lors que l'on souhaite créer du code dynamique, réutilisable et fortement typé.

```ts
type Point = { x: number; y: number };
type P = keyof Point;
//   type P = "x" | "y"
```
Si l'objet possède une signature d'index, l'opérateur retourne le type de cet index.

```ts
type Arrayish = { [n: number]: unknown };
type A = keyof Arrayish;
// type A = number

type Mapish = { [k: string]: boolean };
type M = keyof Mapish;
// type M = string | number
```
### Quelques cas d'usage
* Le getter générique - si l'on veut créer une fonction qui doit récupérer la valeur d'une clé dans un objet, `keyof` permet d'interdire le passage d'une clé qui n'existe pas.
```ts
function getProperty<T, K extends keyof T>(obj: T, key: K) {
    return obj[key]; // TypeScript sait exactement quel type est retourné !
}

const user = { id: 1, name: "Alice", age: 30 };

// Correct : "name" est bien une clé de l'objet user
const name = getProperty(user, "name"); 

// Erreur de compilation : "email" n'existe pas sur l'objet user
const email = getProperty(user, "email");
```

* Créer des types mappés - `keyof` permet d'itérer sur les clés d'un type existant pour en fabriquer un nouveau (en modifiant ses propriétés à la volée). 
Ex.: transformer toutes les propriétés d'un type en booléen

```ts
interface Visage {
    yeux: string;
    nez: string;
    bouche: string;
}

// On applique un filtre : chaque clé de Visage devient un booléen
type OptionsConfiguration<T> = {
    [K in keyof T]: boolean;
};

// Resultat : { yeux: boolean; nez: boolean; bouche: boolean; }
const maConfig: OptionsConfiguration<Visage> = {
    yeux: true,
    nez: false,
    bouche: true
};
```

## L'opérateur de type `typeof`
En JS, cet opérateur existe et est utilisé pour obtenir le type d'une valeur lors de l'exécution du code.

Dans le contexte de TS, cet opérateur est ajouté pour faire référence au type d'une variable ou d'une propriété existante afin de typer une nouvelle variable. Il s'utilise pour extraire la signature ou le type d'une valeur existante (variable, fonction, objet).

* Typer à partir d'une variable - Il peut permettre de dupliquer le type d'une variable existante sans avoir à le réécrire manuellement.
```ts
let message = "Bonjour le monde";

// 'copie' prend automatiquement le type 'string'
let copie: typeof message; 
copie = "Une autre chaîne"; // Valide
```
* Typer un objet complexe - Il évite de déclarer une interface ou un type redondant pour un objet déjà initialisé.
```ts
const configuration = {
  theme: "dark",
  dimensions: { width: 1920, height: 1080 },
  logsEnabled: true
};

// TypeScript génère automatiquement un type basé sur la structure de l'objet
type ConfigType = typeof configuration;

// Utilisation du type généré
const nouvelleConfig: ConfigType = {
  theme: "light",
  dimensions: { width: 1280, height: 720 },
  logsEnabled: false
};
```
En soi, cet opérateur n'a pas grand intérêt; il faut le combiner avec d'autres opérateurs de type pour qu'il ait plus de sens. `typeof` devient particulièrement utile lorsqu'il est combiné avec des opérateurs comme `ReturnType` (qui extrait le type de retour d'une fonction). 
```ts
function genererUtilisateur() {
  return {
    id: 42,
    nom: "Alice",
    roles: ["admin", "user"]
  };
}

// ❌ ERREUR : 'genererUtilisateur' est une valeur, pas un type
type MauvaisType = ReturnType<genererUtilisateur>; 

//  CORRECT : On extrait d'abord le type de la fonction avec typeof
type Utilisateur = ReturnType<typeof genererUtilisateur>;

/* Le type 'Utilisateur' est désormais équivalent à :
{
  id: number;
  nom: string;
  roles: string[];
}
*/
```
L'utilitaire `ReturnType<T>` attend un type de fonction et non pas la fonction elle-même.

:warning: TS interdit l'usage de `typeof` sur des expressions de code ou des exécutions de fonctions. Le code écrit à l'intérieur d'un bloc de type TS n'est jamais exécuté au runtime. Il disparaît après la compilation.

```ts
function notifier(msg: string) {
  return { succes: true };
}

// ❌ ERREUR : Impossible d'exécuter une fonction dans un contexte de type
let resultat: typeof notifier("Test"); 

//  CORRECT : On récupère le type de retour de la fonction de manière globale
let vraiResultat: ReturnType<typeof notifier>;
```

## Indexed Access types
Les types d'accès indexés permettent de rechercher et d'extraire le type d'une propriété spécifique à partir d'un autre type, garantissant ainsi qu'une modification sur le type principal se répercute automatiquement partout ailleurs.

```ts
type Personne = { age: number; nom: string; actif: boolean };

// Exemple de base :
type TypeAge = Personne["age"]; // Le type extrait est 'number'
```
Cela a plusieurs usages:
* éviter la duplication de types: au lieu de redéfinir manuellement le type d'une variable qui doit correspondre à la propriété d'un objet, on extrait dynamiquement son type.
* avoir une sécurité à la saisie: TS lève une erreur si l'on tente d'accéder à une propriété inexistante.
* extraire plusieurs types simultanément: l'index utilisé peut être un type complexe
    * avec une union des clés:
    ```ts
    type NomOuAge = Personne["nom" | "age"]; // Type : string | number
    ```
    * avec l'opérateur `keyof`:
    ```ts
    type TousLesTypes = Personne[keyof Personne]; // Type : string | number | boolean
    ```
* capturer le type des éléments d'un tableau: en utilisant le mot-clé `number` comme index, on peut extraire le type des objets contenus dans un tableau.
```ts
const ListeUtilisateurs = [
  { nom: "Alice", age: 15 },
  { nom: "Bob", age: 23 }
];

// Cas d'usage : Extraire le type d'un seul utilisateur du tableau
type Utilisateur = typeof ListeUtilisateurs[number]; 
// Type généré : { nom: string; age: number; }

// Cas d'usage : Extraire uniquement le type de la propriété 'age' du tableau
type TypeAgeUtilisateur = typeof ListeUtilisateurs[number]["age"]; 
// Type généré : number
```

:warning: Pas de variables (`const`) comme index. On ne peut pas utiliser la valeur d'une variable pour indexer un type. Si on doit créer une référence réutilisable, il faut créer un alias de type dédié.

```ts
const maCle = "age";
type Erreur = Personne[maCle]; // ❌ Erreur : 'maCle' fait référence à une valeur

type MaCleType = "age";
type Correct = Personne[MaCleType]; //  Valide : Le type extrait est 'number'
```

## Conditional types
Les types conditionnels permettent de déterminer dynamiquement un type en fonction d'une condition appliquée à d'autres types:
La syntaxe reprend la structure des expressions conditionnelles JavaScript.
```ts
TomeType extends OtherType ? TrueType : FalseType
```
Ex.:
```ts
interface Animal { live(): void; }
interface Dog extends Animal { woof(): void; }

// Dog hérite d'Animal, donc l'évaluation donne le type `number`
type Example1 = Dog extends Animal ? number : string; // Resultat: number

// RegExp n'hérite pas d'Animal, donc l'évaluation donne le type `string`
type Example2 = RegExp extends Animal ? number : string; // Resultat: string
```

Associés aux génériques, les types conditionnels évitent la démultiplication complexe de surcharges de fonctions au sein dune API. Pour adapter un type de retour au type d'entrée, il faut déclarer une surcharge pour chaque type spécifique, plus une surcharge globale pour l'union.
Ex. du problème:
```ts
interface IdLabel { id: number; }
interface NameLabel { name: string; }

// Nécessite 3 signatures distinctes :
function createLabel(id: number): IdLabel;
function createLabel(name: string): NameLabel;
function createLabel(nameOrId: string | number): IdLabel | NameLabel;
function createLabel(nameOrId: string | number): IdLabel | NameLabel {
  throw "unimplemented";
}
``` 
Un seul type conditionnel générique remplace l'ensemble des surcharges.

Ex. optimisé avec un type conditionnel:
```ts
type NameOrId<T extends number | string> = T extends number ? IdLabel : NameLabel;

// Une seule fonction générique suffit :
function createLabel<T extends number | string>(idOrName: T): NameOrId<T> {
  throw "unimplemented";
}

let a = createLabel("typescript"); // Type: NameLabel
let b = createLabel(2.8);          // Type: IdLabel
let c = createLabel(Math.random() ? "hello" : 42); // Type: NameLabel | IdLabel
```

À l'instar du rétrécissement de type (type narrowing), la branche "vrai" d'un type conditionnel apporte des garanties sur la structure du type passé en paramètre, permettant d'accéder à ses propriétés en toute sécurité. Autrement dit, chercher à lire une propriété sur un type générique non contraint génère une erreur de compilation alors que l'usage de `extends` dans le type conditionnel garantit la présence de la propriété et permet de fournir une valeur de repli (comme `never`) si la condition n'est pas rempli.

Ex. d'accès sécurisé et de valeur par défaut: 
```ts
// Extrait la propriété "message" si elle existe, sinon renvoie `never`
type MessageOf<T> = T extends { message: unknown } ? T["message"] : never;

interface Email { message: string; }
interface Dog { bark(): void; }

type EmailMessage = MessageOf<Email>; // Resultat: string
type DogMessage = MessageOf<Dog>;     // Resultat: never
```

Ex. d'accès dans un tableau
```ts
// Si T est un tableau, renvoie le type de ses éléments (T[number]), sinon renvoie T
type Flatten<T> = T extends any[] ? T[number] : T;

type Str = Flatten<string[]>; // Resultat: string
type Num = Flatten<number>;   // Resultat: number
```
**Types conditionnels distributifs**
Lorsqu'un type conditionnel reçoit un type union via un paramètre générique, il s'applique automatiquement à chaque membre de l'union individuellement. Autrement dit `(A|B) extends T ? X : Y` devient `(A extends T ? X : Y) | (B extends T ? X : Y)`.
Pour désactiver la distributivité, il faut entourer chaque côté du mot-clé `extends` avec des crochets `[...]`.

Ex. de comportement distributif
```ts
type ToArray<Type> = Type extends any ? Type[] : never;

// L'union `string | number` est distribuée : ToArray<string> | ToArray<number>
type StrArrOrNumArr = ToArray<string | number>; // Resultat: string[] | number[]
```

Ex. de désactivation de la distributivité
```ts
// L'utilisation des crochets empéche la distribution
type ToArrayNonDist<Type> = [Type] extends [any] ? Type[] : never;

// L'union est traitée comme un tout
type ArrOfStrOrNum = ToArrayNonDist<string | number>; // Resultat: (string | number)[]
```

## l'opérateur `infer`
Le mot-clé `infer` s'utilise dans la branche de comparaison d'un type conditionnel pour déclarer et extraire automatiquement un type sans avoir à manipuler la structure manuellement. Il évite les accès indexés complexes en déduisant directement le type cible. Lorsqu'il est appliqué à une fonction possédant plusieurs signatures, `infer` effectue l'inférence à partir de la dernière signature.

Ex. d'extraction de type de tableau avec `infer`:
```ts
// Déclare la variable 'Item' directement dans la condition
type Flatten<Type> = Type extends Array<infer Item> ? Item : Type;
```

Ex. d'extraction du type de retour d'une fonction: 
```ts
type GetReturnType<Type> = Type extends (...args: never[]) => infer Return ? Return : never;

type Num = GetReturnType<() => number>; // Resultat: number
type Bools = GetReturnType<(a: boolean, b: boolean) => boolean[]>; // Resultat: boolean[]
``` 