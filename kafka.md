# KAFKA

## Présentation de Kafka
Kafka est une plateforme distribuée de streaming d'évènements. Elle dispose de 3 capacités clés:
* publier et consommer un flux d'évènements (comme une queue ou un système de messagerie)
* stocker le flux d'évènements de manière durable avec une tolérance à la faute
* traiter de manière continue le flux d'évènements 

Elle est dite distribuée car elle s'exécute sur plusieurs machines mais apparaît comme un seule service unifié.
Kafka permet de traiter des millions d'évènements par seçonde. Chaque évènement dans un topic est appelé message et se compose de 3 parties:
* une clé qui identifie la source du message
* une valeur qui contient la donnée du message
* un timestamp qui marque le moment exact oû l'évènement s'est produit
Les topics sont l'abstraction pour stocker et traiter les données. Les topics ne sont pas des queues dans le sens oû les messages consommés restent disponibles et ne sont pas perdus. Les topics Kafka sont des logs puissants et immuables qui vous permettent de stocker, de traiter et de rejouer des flux d'événements de manière fiable, tout en conservant intact l'intégralité du contexte historique. 
Les topics se composent de partitions. Le partitionnement divise donc les logs d'un topic en plusieurs partitions (des logs plus petits) qui sont stockés sur plusieurs différentes machines, ce qui permet à Kafka de gérer un grand nombre de données (plutôt que d'être limité par la capacité d'une seule machine). Les messages qui ont la même clé sont persistés dans la même partition ce qui guarantie l'ordre de traitement pour cette clé.
Ce sont les partitions qui permettent à Kafka de scaler massivement tout en maintenant l'ordre de traitement des messages.

Les brokers (courtiers) sont les serveurs qui conservent les données et traitent les requêtes. Chaque instance du serveur kafka est un broker et les partitions des topics vivent dans un broker. Un groupe de brokers forme un cluster. Historiquement, Kafka utilisait zookeeper pour gérer les métadonnées et coordoner les brokers. Depuis kafka 4.0, zookeeper a été remplacé par Kraft.
Kafka assure aussi la durabilité et la tolérance à la faute par la réplication. Chaque partition de chaque topic est copié à travers plusieurs serveurs ce qui permet de ne pas perdre les données en cas de coupure réseau ou si un serveur est perdu.
Les producteurs sont les applications clientes qui écrivent de la donnée dans le cluster kafka. Les producteurs envoient donc les messages dans les topics. Le client producteur de Kafka gère:
* le choix de la partition dans laquelle le message sera ajouté (via round-robin ou en hashant la clé)
* les retries, acks et l'idempotence
Les consommateurs sont les applications qui lisent la donnée depuis les topics kafka. Le consommateur s'abonne à un ou plusieurs topics et entre ainsi dans une boucle infini, continuellement requêtant de nouveaux messages à traiter. De son côté, Kafka traque l'offset de chaque message consommé et conserve chaque offset dans un topic interne. Si un consommateur est redémarré, l'offset du dernier message consommé est connu et la consommation peut reprendre depuis cet offset là.
Kafka parallélise la consommation des partitions d'un topic à travers les groupes de consommateurs. Kafka assigne une unique partition à un consommateur dans le groupe.

## Différences entre rabbitmq et kafka
Le but d'un broker de message: permettre la communication entre un producteur de messages et un consommateur de manière découplé. Certains brokers utilisent une implémentation à bases de queue tandis que d'autres privilégient le système de Pub/Sub.

Tous les deux sont des courtiers de messages. Ils transportent des messages, des évènements et sont très utilisés dans les architectures distribués.

Kafka => modèle "pull": Les messages sont stockés dans un log (append-only) sur le disque. Les consommateurs vont chercher les messages; ils peuvent lire les messages par batch.

RabbitMQ  => modèle "push": le broker pousse les messages vers les consommateurs. Il s'agit d'un système de file d'attente basé sur des échanges et des règles de routage. L'inconvénient c'est que le consommateur peut se retrouver submergé si trop de messages.

En termes de débit réseau (performances), Kafka peut traiter 1 million de messages par seçonde alors que RabbitMQ tourne autour de 10K messages par seçonde mais avec une latence faible. Kafka fonctionne comme un journal distribué de flux d'évènements, tandis que RabbitMQ fonctionne comme un broker de messages.

Kafka utilise les clés de partitionnement pour assurer l'ordre des messages (non pris en charge par RabbitMQ). RabbitMQ permet de définir des priorités par message (indisponible chez Kafka).
Kafka retient les messages après leur consommation selon une politique de retention pour pouvoir les rejouer. RabbitMQ les supprime après leur consommation.
Kafka est plus complexe à déployer (besoin de Kraft) que RabbitMQ.
Chez Lalalab, on utilisait RabbitMQ pour traitement de tâches asynchrones (mettre à jour le status des commandes partis au labo) et chez Sensefuel, on se servait de Kafka pour du streaming d'évènements temps réel et des pipelines de données à grande échelle (Kafka -> Logstash -> Elasticsearch)