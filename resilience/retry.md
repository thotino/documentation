# Retry
Ce pattern permet à une application de gérer les pannes transitoires (perte de réseau temporaire, indisponibilité du service, expiration de délai) en réessayant de manière transparente une opération échouée.

## Les stratégies de retry
Lorsqu'un échec est détecté, le client peut adopter l'une des stratégies suivantes:

* Cancel (annulation): l'échec n'est pas transitoire ou l'opération a peu de chances de réussir, abandonner et signaler une exception. 

* Retry immediately (réessayer immédiatement): si l'échec est rare et inhabituelle (corruptin d'un paquet réseau), relancer l'opération.

* Retry after delay (réessayer après un délai): idéal pour les problèmes de connectivité ou de surcharge, en espaçant les tentatives (de manière incrémentale ou exponentielle), pour éviter de surcharger davantage le service.
### Jitters
<!-- TODO: complete with the jitters documentation -->
## Points clés à considérer lors de l'implémentation
* Ajuster le nombre de tentatives et les délais selon les exigences métier
* Idempotence: s'assurer que l'opération peut être exécutée pusieurs fois sans effets secondaires indésirables. Par défaut, ce pattern s'applique uniquement sur les méthodes idempotentes (GET, PUT, PATCH, DELETE). Les codes HTTP 408 (request timeout), 429 (too many requests), 502 (Bad Gateway), 503 (Service unavailable) et 504 (Gateway timeout) justifient un retry. 
* Si l'en-tête `Retry-After` est fourni dans la réponse, respecter le délai fourni. Ajouter éventuellement un jitter (un délai random avant le retry). `ky` gère bien le retry et le timeout.

Sources: 
* [Azure blog post](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry)
* [Oneuptime blog post](https://oneuptime.com/blog/post/2026-01-06-nodejs-retry-exponential-backoff/view)