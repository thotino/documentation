# TypeScript --- Les types utilitaires

Les types utilitaires (disponibles globalement dans TS) évitent d'avoir à réécrire des types manuellement. On peut adapter des types existants sans dupliquer du code. Ces types permettent d'ajuster des types existants sans les définir manuellement. 
Ils sont pratiques pour la mise à jour partielle d'objets, la transformation de données, le typage d'API, l'extraction de sous-types, etc.

## **Transformation de propriétés d'objet**
### `Partial<T>`

Transforme un type `T` en un type où **toutes** les propriétés
deviennent optionnelles. Utile pour représenter des objets partiels (par exemple, des mises à jour partielles). Parcourt toutes les propriétés de `T` et ajoute un `?` à chacune.

#### Cas simple

``` ts
interface ServerConfig {
  host: string;
  port: number;
  useSsl: boolean;
}

const defaultCfg: ServerConfig = {
  host: "localhost",
  port: 3000,
  useSsl: false,
};

function updateConfig(cfg: ServerConfig, patch: Partial<ServerConfig>): ServerConfig {
  return { ...cfg, ...patch };
}

const newCfg = updateConfig(defaultCfg, { port: 8080 });
```

#### Cas avancé

``` ts
interface User {
  id: string;
  name: string;
  email: string;
  role: "admin" | "user";
}

type UpdateUserBody = Partial<Omit<User, "id">>;

// Exemple d’utilisation avec Express
app.patch("/user/:id", (req, res) => {
  const updates: UpdateUserBody = req.body;
  // appliquer uniquement les champs présents...
});

```

### `Required<T>`

Rend toutes les propriétés d'un type `T` obligatoires même si elles étaient optionnelles. Contraire de `Partial`. Supprime les `?` de toutes les propriétés.

#### Cas simple

``` ts
interface LogOptions {
  level?: "info" | "warn" | "error";
  timestamp?: boolean;
}

const finalOpts: Required<LogOptions> = {
  level: "info",
  timestamp: true,
};
```

<!-- #### Cas avancé

``` ts
interface AppConfig {
  dbUrl: string;
  port: number;
  apiKey: string;
}

type PartialConfig = Partial<AppConfig>;

function finalizeConfig(cfg: PartialConfig): Required<AppConfig> {
  if (!cfg.dbUrl || !cfg.port || !cfg.apiKey) {
    throw new Error("Config incomplete");
  }
  return cfg as Required<AppConfig>;
}

``` -->

### `Readonly<T>`

Rend toutes les propriétés d'un type `T` en lecture seule (interdit les réassignations). Pratique pour des objets immuables.

#### Cas simple

``` ts
const config: Readonly<{ port: number; env: string }> = {
  port: 3000,
  env: "production"
};

// config.port = 4000; // Échoue — immuable

```

#### Cas avancé

``` ts
interface AppState {
  startedAt: Date;
  version: string;
}

const state: Readonly<AppState> = {
  startedAt: new Date(),
  version: "1.0.0",
};

// Garantir qu’aucun code ne modifie `state` par la suite

```

### `Record<K, T>`

Crée un type objet à clés `K` et valeurs `T`. Crée un type objet dont les clés sont issues d'un ensemble `K`, et dont les valeurs ont le type `T`. Pratique pour définir des mappings indexés.

#### Cas simple

``` ts
type Route = "/login" | "/logout" | "/user";
type Handler = (req: Request, res: Response) => void;

const routes: Record<Route, Handler> = {
  "/login": loginHandler,
  "/logout": logoutHandler,
  "/user": userHandler,
};
```

#### Cas avancé

``` ts
type Env = "development" | "staging" | "production";
interface DBConfig { host: string; port: number; }

const dbConfigs: Record<Env, DBConfig> = {
  development: { host: "localhost", port: 5432 },
  staging: { host: "staging.db.local", port: 5432 },
  production: { host: "prod.db.example", port: 5432 },
};
```

### `Pick<T, K>`

Sélectionne uniquement certaines propriétés. Crée un type en sélectionnant seulement un sous-ensemble `K` des propriétés de `T`. Utile pour extraire une "vue" simplifiée d'un type.

#### Cas simple

``` ts
interface User {
  id: string;
  name: string;
  email: string;
  passwordHash: string;
}

type PublicUser = Pick<User, "id" | "name" | "email">;
```

#### Cas avancé

``` ts
interface FullUser {
  id: string;
  name: string;
  email: string;
  passwordHash: string;
  createdAt: Date;
  updatedAt: Date;
}

type UserResponse = Pick<FullUser, "id" | "name" | "email" | "createdAt">;
```

### `Omit<T, K>`

Exclut des propriétés. Crée un type en excluant un sous-ensemble `K` de propriétés de `T`. Utile pour supprimer certaines propriétés d'un type.

#### Cas simple

``` ts
interface Config {
  port: number;
  apiKey: string;
  dbPassword: string;
}

type PublicConfig = Omit<Config, "apiKey" | "dbPassword">;
```

#### Cas avancé

``` ts
interface User {
  id: string;
  name: string;
  email: string;
}

type NewUser = Omit<User, "id">;

function createUser(data: NewUser) {
  const id = generateId();
  // ...
}

```


## **Transformation de types union**
### `Exclude<UnionType, ExcludedMembers>`

À partir d'un type union, enlève les membres assignables à `ExcludedMembers`. Permet de filtrer des unions.

#### Cas simple

``` ts
type Status = "pending" | "approved" | "rejected";
type FinalStatus = Exclude<Status, "pending">; // "approved" | "rejected"

```

#### Cas avancé

``` ts
type Event =
  | { type: "connect"; ts: number }
  | { type: "disconnect"; ts: number }
  | { type: "data"; payload: Buffer };

type NonDataEvent = Exclude<Event, { type: "data"; payload: Buffer }>;
// uniquement connect ou disconnect

```

### `Extract<T, U>`

Garde uniquement les membres assignables à `U`. À partir d'un type union `T`, extrait les membres assignables à `U`. L'inverse de `Exclude`.

#### Cas simple

``` ts
type MaybeNumber = string | number | null;
type OnlyString = Extract<MaybeNumber, string>; // string

```

#### Cas avancé

``` ts
type Event =
  | { type: "connect"; ts: number }
  | { type: "disconnect"; ts: number }
  | { type: "data"; payload: Buffer };

type DataEvent = Extract<Event, { type: "data"; payload: Buffer }>;
```

### `NonNullable<T>`

Retire `null` et `undefined` d'un type `T`. Utilisé pour garantir qu'une valeur existe réellement.

#### Cas simple

``` ts
type MaybeNum = number | null | undefined;
type DefinitelyNum = NonNullable<MaybeNum>; // number

```

#### Cas avancé

``` ts
type UserData = {
  name: string | null;
  email: string | null;
  age: number | null;
};

type ValidUserData = {
  [K in keyof UserData]: NonNullable<UserData[K]>;
};

function createUser(data: ValidUserData): UserData {
  return data;
}

```


## **Extraction de types depuis des fonctions**
### `Parameters<T>`

Extrait les paramètres d'une fonction. Si `T` est un type fonction, génère un tuple représentant les types des paramètres de cette fonction.

#### Cas simple

``` ts
function handler(req: Request, res: Response, next: () => void) { /* ... */ }

type HandlerArgs = Parameters<typeof handler>; 
// [Request, Response, () => void]

```

#### Cas avancé

``` ts
function logCalls<T extends (...args: any[]) => any>(fn: T) {
  return (...args: Parameters<T>): ReturnType<T> => {
    console.log("Calling with", args);
    return fn(...args);
  };
}

```

### `ConstructorParameters<T>`

Extrait les paramètres du constructeur. Si `T` est un constructeur (classe ou fonction constructeur), génère un tuple avec les types des arguments du constructeur. Sinon `never`. Utile pour inférer les arguments d'un constructeur sans redéfinir le type manuellement

#### Cas simple

``` ts
class DBConnection {
  constructor(host: string, port: number) { /* ... */ }
}

type ConnArgs = ConstructorParameters<typeof DBConnection>; // [string, number]

function makeDbConnection(...args: ConnArgs) {
  return new DBConnection(...args);
}

```

<!-- #### Cas avancé

``` ts
function factory<C extends new (...args: any[]) => any>(
  ctor: C,
  ...args: ConstructorParameters<C>
): InstanceType<C> {
  return new ctor(...args);
}

const db = factory(DBConnection, "localhost", 5432);

``` -->

### `ReturnType<T>`

Extrait le type retourné. Si `T` est une fonction, donne le type de ce que la fonction retourne. Pratique pour garder les types synchronisés, par exemple pour des callbacks, des wrappers, des APIs, etc.

#### Cas simple

``` ts
function getUserSync(id: string) {
  return { id, name: "Alice" };
}

type User = ReturnType<typeof getUserSync>;
// { id: string; name: string; }

```

#### Cas avancé

``` ts
function fetchUser(id: string): Promise<{ id: string; name: string }> {
  /* ... */
}

type UserPromise = ReturnType<typeof fetchUser>; // Promise<{ id: string; name: string }>
type User = Awaited<UserPromise>;                // { id: string; name: string }

```

#### Autre cas avancé
```ts
const selectors = {
  user: () => ({ name: "A" }),
  count: () => 42
};

type SelectorResults = {
  [K in keyof typeof selectors]: ReturnType<typeof selectors[K]>
};

```

### `InstanceType<T>`

Extrait le type d'une instance créée par un constructeur `T`.

#### Cas simple

``` ts
class Logger {
  level: string;
  constructor(level: string) {
    this.level = level;
  }
}

type LoggerInstance = InstanceType<typeof Logger>; // Logger

```

#### Cas avancé

``` ts
class ServiceA { /* ... */ }
class ServiceB { /* ... */ }

const services = {
  a: ServiceA,
  b: ServiceB,
};

type ServiceInstances = {
  [K in keyof typeof services]: InstanceType<typeof services[K]>;
};

const instantiated: ServiceInstances = {
  a: new ServiceA(),
  b: new ServiceB(),
};

```

### `Awaited<T>`

Déroule une promesse. Si `T` est une promesse (ou un type pouvant contenir des promesses imbriquées), déroule la promesse et renvoie le type résolu.

#### Cas simple

``` ts
async function fetchData(): Promise<{ data: string }> {
  return { data: "ok" };
}

type Data = Awaited<ReturnType<typeof fetchData>>; // { data: string }

```

#### Cas avancé

``` ts
async function getUser(id: string): Promise<{ id: string; name: string }> { /* ... */ }
async function getPosts(userId: string): Promise<{ posts: string[] }> { /* ... */ }

type User = Awaited<ReturnType<typeof getUser>>;
type Posts = Awaited<ReturnType<typeof getPosts>>;

async function getUserWithPosts(id: string): Promise<User & Posts> {
  const u = await getUser(id);
  const p = await getPosts(id);
  return { ...u, ...p };
}

```

<!-- ### `ThisType<T>`
Marqueur spécial pour indiquer le type de `this` dans des objets litteraux - utile pour typer correctement `this` dans des méthodes, sans recourir à des `class`. Ce type n'est pas une transformation.

Ex.:
```ts
type ObjectDescriptor<D, M> = {
  data?: D;
  methods?: M & ThisType<D & M>;
};

function makeObject<D, M>(desc: ObjectDescriptor<D, M>): D & M {
  /* ... */
}

``` -->

Sources:
* [La doc de TypeScript](https://www.typescriptlang.org/docs/handbook/utility-types.html)