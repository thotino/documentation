# Bulkhead
Ce pattern vise à isoler les éléments d'une application en pools pour empêcher qu'une défaillance ou une surcharge dans une partie du système ne se propage (effet de cascade). Autrement dit, il s'agit de cloisonner les ressources pour isoler les défaillances et maîtriser la charge, in-process et en système distribué. Le principe: limiter les ressources alloués à chaque composant fonctionnel, de façon à maîtriser l'impact maximal qu'une dégradation ou une forte charge peut provoquer.

Ce pattern addresse des problématiques tels que:
* l'épuisement des ressources: un service défaillant ou lent sature les connexions dun consommateur, l'empêchant d'accéder aux autres services
* la surcharge par un client: de nombreuses requêtes dun seul client peuvent monopoliser les ressources et bloquer l'accès aux autres utilisateurs

Ce pattern isole les pannes, ce qui empêche les défaillances en cascade et préserve les fonctionnalités des parties saines de l'application. Il permet aussi de configurer des pools prioritaires pour les services et consommateurs critiques.

Sources:
* [Blog post](https://antoinecoulon.com/fr/blog/bulkhead/)
* [Oneuptime blog post](https://oneuptime.com/blog/post/2026-01-24-bulkhead-pattern-nodejs/view)