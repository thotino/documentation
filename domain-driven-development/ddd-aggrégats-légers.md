# DDD - LES AGGREGATS LEGERS
## Les aggrégats massifs
L'erreur courante est de concevoir les objets du domaine en fonction de ce qu'ils __contiennent__ plutôt que de ce qu'ils __font__, créant ainsi des classes fourre-tout.
L'anti-pattern consiste à créer une "classe fourre-tout", pour garantir toutes les règles métier. Ex.: L'agrégat `Project` stocke en mémoire toutes ses tâches, membres et documents. En conséquence, on doit charger l'agrégat complet avant une modification. Si on veut juste ajouter un document, la base de données doit remonter tout l'arbre du projet, ce qui crée des verrous, des problèmes de performance et de conflits.
Ex. d'agrégat massif à éviter:
```typescript
enum ProjectStatus { Active, Completed }

class Project {
    public id: string;
    public status: ProjectStatus;
    
    // Le projet charge toutes les entités enfants
    private tasks: ProjectTask[] = [];
    private members: TeamMember[] = [];
    private documents: Document[] = [];

    // Toutes les règles sont concentrées ici
    public assignTask(title: string, assignee: TeamMember): void {
        if (!this.members.some(m => m.id === assignee.id)) {
            throw new Error("Assignee must be a project member.");
        }
        this.tasks.push(new ProjectTask(title, assignee));
    }
}
```

## Les aggrégats légers
La règle d'or est de regrouper uniquement les données qui doivent être cohérentes au sein de la même transaction. Si deux données n'ont pas besoin d'être modifiées simultanément, elles doivent être séparées.
Par exemple, si attacher un document à un projet n'a pas besoin de connaître les membres du projet, alors le document doit être un agrégat séparé. Les avantages de cette séparation: requêtes plus rapides, moins de blocages en base de données et un code plus facile à maintenir.

Ex de refacto en agrégats légers:
```typescript
// L'agrégat Projet est allégé
class Project {
    public id: string;
    public status: ProjectStatus;

    public complete(): void {
        this.status = ProjectStatus.Completed;
    }
}

// Le Document devient son propre agrégat, lié par l'ID
class Document {
    public id: string;
    public projectId: string; // Lien de référence uniquement
    public name: string;

    private constructor(projectId: string, name: string) {
        this.id = crypto.randomUUID();
        this.projectId = projectId;
        this.name = name;
    }

    // Le document gère ses propres règles locales
    public static attach(projectId: string, name: string): Document {
        if (!name || name.trim() === '') {
            throw new Error("Document name is required.");
        }
        return new Document(projectId, name.trim());
    }
}
```

## Orchestration
Lorsque l'on sépare les aggrégats, certaines règles métier impliquent soudainement deux entités distinctes. Il faut alors répartir le code très explicitement:
* le service de domaine (_Domain Service_): gère uniquement la logique métier inter-agrégats, sans toucher à la base de données
* le service d'application (_Application Service_): gère l'orchestration (charger depuis la base de données, appeler le service de domaine, sauvegarder)
Ex. d'orchestration:
```typescript
// 1. Service de Domaine (Logique métier pure)
class DocumentDomainService {
    public ensureCanAttach(project: Project): void {
        if (project.status === ProjectStatus.Completed) {
            throw new Error("Cannot attach documents to a completed project.");
        }
    }
}

// 2. Service d'Application (Orchestration & Infrastructure)
class DocumentApplicationService {
    constructor(
        private projectRepo: IProjectRepository,
        private documentRepo: IDocumentRepository,
        private domainService: DocumentDomainService
    ) {}

    public async attachDocument(projectId: string, fileName: string): Promise<void> {
        // Chargement
        const project = await this.projectRepo.getById(projectId);
        
        // Vérification de la règle inter-agrégats
        this.domainService.ensureCanAttach(project);
        
        // Création de l'agrégat léger et sauvegarde
        const document = Document.attach(projectId, fileName);
        await this.documentRepo.add(document);
    }
}
```

## Pièges courants et limites de cohérence
Réduire la taille des aggrégats est bénéfique, mais un mauvais découpage crée de nouveaux problèmes.
* Erreur #1: confusion des services: un service de domaine ne doit contenir que des règles métier. Faire appel à la base de données ou gérer les sauvegardes relève uniquement du service d'application.
* Erreur #2: découper selon la taille de la BDD, et non selon le métier
Ex. d'une bonne frontière de cohérence:
```typescript
enum TaskStatus { Todo, InProgress, Done }

class ProjectTask {
    public id: string;
    public assigneeId?: string; // Doit rester ici pour protéger la règle métier
    public status: TaskStatus;

    public assignTo(assigneeId: string): void {
        this.assigneeId = assigneeId;
    }

    public start(): void {
        // L'invariant (la règle absolue) est garanti de manière interne
        if (!this.assigneeId) {
            throw new Error("A task must be assigned before it can start.");
        }
        this.status = TaskStatus.InProgress;
    }
}
```
## Symptômes d'un mauvais découpage
Si l'un des éléments suivants est constaté, le découpage est probablement incorrect: 
* vous devez charger plusieurs aggrégats pour vérifier une seule rêgle de cohérence simple
* des états temporaires invalides apparaissent et sont jugés inacceptables par les experts métier.
* une simple action utilisateur nécessite la mise en place complexe de transactions distribuées.

## Illustrations
### dans la fintech
Imaginons un portefeuille numérique où un utilisateur possède des soldes dans plusieurs devises (EUR, USD, GBP). L'utilisateur souhaite convertir 100 EUR en USD. La tentation est de créer un immense agrégat `Wallet` qui centralise tout: les soldes de toutes les devises, l'historique de toutes les transactions et même la logique de conversion.
Ex. à éviter:
```typescript
class Wallet {
    public userId: string;
    // Contient TOUS les soldes et TOUT l'historique
    public balances: Map<string, number> = new Map();
    public transactions: TransactionHistory[] = [];

    // L'agrégat fait trop de choses et nécessite des données externes (taux)
    public convertCurrency(fromCurrency: string, toCurrency: string, amount: number, rate: number): void {
        const currentBalance = this.balances.get(fromCurrency) || 0;
        if (currentBalance < amount) throw new Error("Insufficient funds");

        this.balances.set(fromCurrency, currentBalance - amount);
        const converted = amount * rate;
        this.balances.set(toCurrency, (this.balances.get(toCurrency) || 0) + converted);
        
        this.transactions.push(new TransactionHistory(fromCurrency, toCurrency, amount, converted));
    }
}
```
Nous devons définir les frontières de cohérence.
* le solde d'une devise spécifique ne doit pas tomber en dessous de zéro
* les taux de change vivent leur propre vie (mis à jour par le marché indépendamment des utilisateurs)
Nous découpons donc le système en deux agrégats distincts:
* `Account` (compte par devise): gère uniquement le solde d'une seule devise par utilisateur
* `ExchangeRate` (taux de change): gère le taux actuel entre deux devises

```typescript
// Agrégat 1 : Gère uniquement les règles d'une seule devise (invariant : pas de solde négatif)
class Account {
    public id: string;
    public userId: string;
    public currency: string;
    public balance: number;

    public debit(amount: number): void {
        if (this.balance < amount) {
            throw new Error(`Insufficient funds in ${this.currency} account.`);
        }
        this.balance -= amount;
    }

    public credit(amount: number): void {
        this.balance += amount;
    }
}

// Agrégat 2 : Mis à jour par un système externe, totalement indépendant des utilisateurs
class ExchangeRate {
    public pairId: string; // ex: "EUR_USD"
    public rate: number;
    public lastUpdated: Date;

    public updateRate(newRate: number): void {
        if (newRate <= 0) throw new Error("Rate must be positive.");
        this.rate = newRate;
        this.lastUpdated = new Date();
    }
}
```
La conversion implique désormais 3 agrégats distincts: le compte source, le compte cible et le taux de change. L'opération nécessite de les faire interagir sans les fusionner.
**Le service de domaine (logique métier inter-agrégats)**: il garantit la règle métier de la conversion, mais ne sauvegarde rien.

```typescript
class CurrencyConversionDomainService {
    // Ne prend que des agrégats en paramètres, exécute la logique métier pure
    public executeConversion(source: Account, target: Account, rate: ExchangeRate, amount: number): void {
        if (source.currency + "_" + target.currency !== rate.pairId) {
            throw new Error("Exchange rate pair does not match accounts.");
        }

        const convertedAmount = amount * rate.rate;

        // On modifie les états en mémoire
        source.debit(amount);
        target.credit(convertedAmount);
    }
}
```
**Le service d'application (infrastructure et transaction)**: c'est le chef d'orchestre. Il charge les données, appelle le domaine et valide la transaction globale en base de données.

```typescript
class ConversionApplicationService {
    constructor(
        private accountRepo: IAccountRepository,
        private rateRepo: IRateRepository,
        private domainService: CurrencyConversionDomainService,
        private unitOfWork: IUnitOfWork // Gestionnaire de transaction BDD
    ) {}

    public async convert(userId: string, fromCurrency: string, toCurrency: string, amount: number): Promise<void> {
        // 1. Chargement des agrégats légers nécessaires
        const sourceAccount = await this.accountRepo.getByUserAndCurrency(userId, fromCurrency);
        const targetAccount = await this.accountRepo.getByUserAndCurrency(userId, toCurrency);
        const exchangeRate = await this.rateRepo.getPair(fromCurrency, toCurrency);

        // 2. Début de la transaction de base de données
        await this.unitOfWork.begin();

        try {
            // 3. Exécution de la règle métier croisée
            this.domainService.executeConversion(sourceAccount, targetAccount, exchangeRate, amount);

            // 4. Sauvegarde des agrégats modifiés
            await this.accountRepo.save(sourceAccount);
            await this.accountRepo.save(targetAccount);
            
            // 5. Validation (Commit)
            await this.unitOfWork.commit();
        } catch (error) {
            await this.unitOfWork.rollback();
            throw error;
        }
    }
}
```
Les avantages de ce découpage:
* concurrence isolée: si l'utilisateur reçoit un virement en GBP pendant qu'il convertit des EUR en USD, les opérations ne se bloquent pas mutuellement car ce sont des agrégats `Account` différents
* mise à l'échelle: le système qui met à jour les `ExchangeRate` ne verrouille aucun compte utilisateur
* modularité: l'historique des transactions peut être extrait dans son propre système (via des évènements de domaine par exemple), allégeant encore plus les comptes principaux.

Sources
* [Le post de blog de Denis Kyashif](https://deniskyashif.com/2026/04/04/domain-driven-design-lean-aggregates/)