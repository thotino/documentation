# Circuit Breaker
Analogie avec le disjoncteur électrique: une machine à état (les états: `CLOSE`, `OPEN`, `HALF-OPEN`) pour stopper la dégradation en cascade entre services.

Le pattern du circuit breaker est un mécanisme qui bloque temporairement l'accès à un service distant en cas d'échecs répétés, évitant ainsi de surcharger un système défaillant et d'entraîner des pannes en cascade. Tandis que le retry tente de réitérer une opération en vue d'un succès futur, le circuit breaker empêche d'exécuter une opération suscepetible d'échouer.

## Les 3 états du disjoncteur
* Fermé (Closed): les requêtes sont acheminés normalement. Un compteur comptabilise les échecs récents. Si le seuil d'erreurs est atteint dans un intervalle donnée, le disjoncteur bascue à l'état ouvert.
* Ouvert(Open): Les requêtes échouent immédiatement et renvoient une exception (ou une valeur par défaut) sans solliciter le service défaillant. Un minuteur de délai d'attente est déclenché.
* Semi-ouvert (Half-Open): Un nombre limité de requêtes de test est autorisé. Si elles réussissent, le disjoncteur se ferme. Si l'une d'elles échoue, le disjoncteur retourne à l'état Ouvert. 

Il faut utiliser ce pattern pour prévenir les pannes en cascade, gérer la connectivité intermittente, protéger les dépendances et les ressources et améliorer la résilience.
Les typologies d'erreur:
* Timeout
* service indisponible

Sources:
* [Azure blog post](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)
* [Oneuptime blog post](https://oneuptime.com/blog/post/2026-01-06-nodejs-retry-exponential-backoff/view#circuit-breaker-pattern)

