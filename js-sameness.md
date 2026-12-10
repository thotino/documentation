# LES TESTS D'EGALITE

JS fournit 3 opérations de test d'égalité:
* L'égalité stricte (triple égal)
* L'égalité faible (double égal)
* `Object.is()`

L'égalité faible effectuera une conversion des deux éléments à comparer avant d'effectuer la comparaison.
L'égalité stricte effectuera la même comparaison mais sans conversion préalable; si les types des deux valeurs comparés sont différents, elle renverra tjrs `false`
`Object.is()` se comporte comme l'égalité stricte sauf pour les valeurs `NaN`, `-0` et `+0`.

## L'égalité stricte
Ce test d'égalité stricte est presque tjrs la meilleure des opérations à considérer pour ces tests.
Voici la sémantique utilisée:
* si les opérandes ne sont pas des nombres, une valeur est uniquement égale à elle-même.
* si les opérandes sont des nombres, deux cas limites sont à considérer:
    * 1er cas: pour `+0` et `-0`, le test d'égalité stricte considère qu'il s'agit des mêmes valeurs (`+0 === -0` vaut `true`)
    * 2nd cas: pour `NaN`, le test d'égalité stricte considère qu'il est différent de toutes les valeurs, y compris de lui-même (`NaN === NaN` vaut `false`)

## L'égalité faible
Le test d'égalité faible compare les deux valeurs après les avoir converties en valeurs d'un même type. Une fois converties, la comparaison finale est la même que celle effectuées par l'égalité stricte. Au sens de l'égalité faible, tous les objets sont différents de `undefined` et de `null`.
Certains développeurs considèrent que ce n'est jamais une bonne idée d'utiliser l'égalité faible.

## `Object.is()`
La méthode `Object.is()` permet de déterminer si deux valeurs sont les mêmes. `Object.is()` ne convertit aucune des deux valeurs (contrairement à `==`). Cette égalité est également différente de l'égalité stricte car:
* `Object.is()` ne traite pas `NaN` de la même manière: `Object.is(NaN, NaN)` vaut bien `true`
* `Object.is()` fait la distinction entre `+0` et `-0`: `Object.is(+0, -0)` renvoit bien `false`
Cette fonction utilise l'algo interne d'égalité des valeurs (`SameValue`). L'usage de cette fonction est réservé à des besoins très spécifiques comme la méta-programmation.

Sources: 
* [Utiliser les tests d'égalité](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness)
* [Algo de comparaison d'égalité stricte](https://262.ecma-international.org/5.1/#sec-11.9.6)
* [Algo de comparaison d'égalité abstraite](https://262.ecma-international.org/5.1/#sec-11.9.3)
* [Algo d'égalité des valeurs](https://262.ecma-international.org/5.1/#sec-9.12)
* [Tableau de comparaison en JS](https://dorey.github.io/JavaScript-Equality-Table/)