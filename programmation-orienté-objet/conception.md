# CCONCEPTION ORIENTE OBJET
Un système est un ensemble d'objets qui collaborent, chacun avec un rôle clair. La première étape de la conception orienté objet consiste à identifier les entités du domaine que l'on souhaite modéliser. Ces entités deviennent des classes. Leurs caractéristiques deviennent des attributs, et leurs comportements des méthodes.

**La règle d'or**
Faible couplage et forte cohésion
* une forte cohésion permet de mieux organiser les responsabilités
* un faible couplage limite les dépendances entre les classes

L'objectif est d'avoir des classes spécialisées qui collaborent sans être excessivement dépendantes les unes des autres.

## La cohésion
Une classe doit regrouper des éléments qui vont ensemble. La cohésion mesure à quel point des responsabilités d'une classe sont liées entre elles. Plus elles sont liées, plus la classe est cohésive, et plus elle sera facile à comprendre et à maintenir.

## Le couplage
Le couplage mesure le degré de dépendances entre les classes. Quand le couplage est faible, modifier une classe n'entraîne pas des modifications en cascade dans d'autres classes. Un couplage fort entraîne une réaction en chaîne imprévisible.
Du plus faible au plus fort, on trouve:
* **Le couplage par données**
Les classes échangent des valeurs simples, dont elles ont besoin.

* **Le couplage par structure**
On passe un objet entier alors que la méthode n'en utilise qu'une partie.

* **Le couplage par contrôle**
L'appelant passe un flag qui pilote la logique interne de l'appelé. Ça suppose que l'appelant doit savoir comment l'appelé fonctionne de l'intérieur.
Pour éviter cela, on remplace le flag par du polymorphisme.

* **Le couplage par contenu**
Une classe manipule directement les données internes d'une autre, ce qui viole le principe de l'encapsulation. 


## La séparation des responsabilités
Chaque classe ne doit avoir qu'une seule raison de changer. Si une classe porte trop de responsabilités, elle devient difficile à tester, à comprendre et à faire évoluer.

## Composition plutôt qu'héritage
L'un des pièges de la conception orientée objet est de d'abuser de l'héritage. Pourtant, l'héritage crée un couplage fort et rigide. L'héritage reste pertinent lorsque la relation "est-un" (d'identité) est naturelle, stable et conforme au principe de Liskov.
La composition est plus souple: les capacités se combinent librement et peuvent changer pendant l'exécution. La composition rend la conception plus flexible.

Sources:
- [Cours Uni Strasbourg](https://l2s4p-poo2.pages.unistra.fr/oop-course/conception/)