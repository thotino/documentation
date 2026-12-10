# Rate Limiting
Le rate limit est une méthode de contrôle du nombre de requêtes qu'un client peut faire pendant une période de temps. Cela permet de protéger les APIs contre les abus.

## Les algorithmes de rate limiting
* Fixed window
Cet algorithme compte les requêtes dans un intervalle de temps fixe et discret. C'est d'ailleurs l'algorithme le plus simple.
Les cas d'usage les plus courants:
    * simple limitation du débit d'une API (100 reqs/min)
    * limitation des tentatives de connexion
    * la simplicité et la faible consommation de mémoire importent plus que la précision aux frontières

* Sliding window log
Il s'agit d'enregistrer le timestamp exact de chaque requête dans un ensemble trié. Lorsqu'une nouvelle requête arrive, l'algorithme nettoie les timestamps antérieures à la fenêtre temporelle glissante actuelle, puis compte le nombre d'éléments restants dans l'ensemble. Si le total est inférieure à la limite fixée, le timestamp est ajouté et la requête est autorisée.
À utiliser pour:
    * les APIs à haute valeur ajoutée oû le respect strict des quotas l'emporte sur l'utilisation de la mémoire
    * les cas nécessitant un historique précis des requêtes

* Sliding window counter
Il s'agit d'une approche hybride entre les deux algos précédents. Au lieu de stocker chaque timestamp individuel, il conserve le compteur de la fenètre actuelle et le compteur de la fenêtre précédente. Il offre un meilleur équilibre global entre performances, précision et mémoire.

* Token bucket
Cet algorithme maintient un bucket d'une capacité fixe. Les jetons s'ajoutent au bucket à un taux constant. Chaque nouvelle requête consomme un jeton. Si le bucket est plein, les jetons excédentaires sont perdus. Si le seau est vide, la requête est rejetée. Cet algorithme permet les requêtes en rafale avec des plafonds de débit moyen. 
Il convient pour les scénarios où les clients légitimes ont besoin d'effectuer des pics occasionnels d'activité.

* Leaky bucket
Cet algo traite les requêtes à un rythme constant et régulier, agissant comme un tampon de lissage de trafic. Si les requêtes arrivent plus vite que le taux de traitement, elles s'accumulent dans le bucket. Si le bucket déborde, les requêtes excédentaires sont soit rejetés, soit mises en attente avec un délai.
Ainsi, cet algo permet de:
    * protéger les services en aval des pics de trafic soudains
    * gérer le trafic sous forme de files d'attente lissées   

sources:
* [Tuto Redis](https://redis.io/tutorials/howtos/ratelimiting/)
* [Tuto OneUptime](https://oneuptime.com/blog/post/2026-01-06-nodejs-rate-limiting-no-external-services/view)