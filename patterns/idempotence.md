# IDEMPOTENCE
Une opération est **idempotente** si son exécution répétée produit exactement le même résultat qu'une seule exécution. Les méthodes HTTP `GET`, `PUT` et `DELETE` le sont naturellement, contrairement à `POST`.

### **La clé d'idempotence**
Il est un identifiant unique (souvent un UUID) généré par le client et envoyé dans l'en-tête d'une requête API (comme `POST`). Elle agit comme un "numéro de reçu" pour garantir qu'une action critique ne soit exécutée qu'une seule fois. Contrairement à une clé primaire (générée par le serveur, permanente, identifie une donnée) ou à un identifiant de requête (pour le traçage système), la clé d'idempotence est générée par le client et identifie une intention spécifique.

### **Les avantages principaux**
* Résilience face au réseau: permet de relancer des requêtes en toute sécurité face aux micro-coupures, aux erreurs de timeout ou d'instabilité de connexion
* Prévention des doublons: évite les conséquences désastreuses comme les doubles facturations, les réservations multiples ou les commandes répétées.
* Intégrité des données: assure la cohérence dans les systèmes distribués et les microservices
* Meilleure expérience: sécurise le travail des développeurs (qui consomment l'API) et protège les utilisateurs finaux contre les erreurs système.

### **Bonnes pratiques et pièges**
* Utiliser des formats aléatoires sécurisés comme l'UUIDv4 pour la clé d'idempotence
* Renvoyer exactement la même clé lors d'une nouvelle tentative pour une même opération
* Ne pas réutiliser une clé si le contenu de la requête (comme le montant ou les paramètres) a changé
* Ne pas utiliser des horodatages ou des identifiants incrémentiels, trop faciles à deviner et sujets aux collisions
* Ne pas implémenter des clés pour des requêtes qui sont déjà idempotentes par nature.

SOURCES:
* [Les clés d'idempotence](https://apidog.com/fr/blog/idempotency-key/)