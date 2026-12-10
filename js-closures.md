# CLOSURES

JS est un langage orienté fonctionnel.
Une fonction peut avoir accès à des variables en dehors de celle-ci (variables externes).

Si une variable est déclaré à l'intérieur d'un bloc de code, elle n'est visible qu'à l'intérieur de ce bloc.

## L'environnement lexical
### Les variables
En JS, chaque fonction en cours d'exécution, bloc de code et le script global a un objet associé interne connu sous le nom de __Environnement lexical__.
Cet objet se compose de 2 parties:
* Environnement record: un objet qui stocke toutes les variables locales 
* Une référence à l'environnement lexical externe

Une variable est juste une propriété de l'objet interne **Environnement record** associé au bloc, fonction, script en cours d'exécution.

### Les fonctions déclarations
Ex de fonction déclaration:
```js
function sayHello(name) {
    console.log(`Hello, ${name}`);
}
```
Lorsqu'un environnement lexical est créé, une fonction déclaration est instantanément et complètement initialisée; elle est prête à l'emploi (ce comportement ne s'applique pas aux fonctions expressions qui sont des variables lambda).

### Environnement lexical intérieur et extérieur
Lorsqu'une fonction s'exécute, au début de l'appel, un nouvel environnement lexical est créé automatiquement pour stocker les variables locales et les paramètres de l'appel. Ce nouvel environnement (intérieur) a une référence à l'environnement extérieur.
Lorsque le code veut accéder à une variable, l'environnement lexical est recherché en premier, puis celui externe, puis le plus externe et ainsi de suite jusqu'à celui global. Si la variable n'est trouvée nulle part:
* en mode strict, on lève une erreur
* en mode non strict, on peut créer une nouvelle variable globale (si usage de `var`)

### Retourner une fonction
Ex.: 
```js
function makeCounter() {
    let count = 0;
    return function() {
        return count++;
    };
}
let counter = makeCounter();
```
Toutes les fonctions se souviennent de l'environnement lexical dans lequel elles ont été créées. Toutes les fonctions ont une propriété cachée `[[Environnement]]`, qui garde la référence à l'environnement lexical où elle a été créé.
Une variable est mise à jour dans l'environnement lexical dans lequel elle se trouve.

## Les closures
Une closure est une fonction qui se souvient de ses variables externes et peut y accéder. En JS, toutes les fonctions sont naturellement des closures. Elles gardent dans la propriété `[[Environnement]]` une réf à l'environnement lexical externe qui les a vu naître.

Sources:
* [javascript.info - les closures](https://fr.javascript.info/closure)
* [MDN - guide sur les closures](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Closures)