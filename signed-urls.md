# Les URLs signés
Les URLs signées sont un mécanisme très courant dans les architectures cloud modernes. Elles permettent de donner un accès temporaire et limités à une ressource privé sans avoir à rendre cette ressource publique ni à transmettre des identifiants.
Elles sont une façon de déléguer temporairement l'accès à une ressource privée.
Elles sont intéressantes surtout pour décharger le backend:
__sans url signée__
```
Client -> Backend -> Cloud Storage -> Backend -> Client
```
Le serveur devient un intermédiaire pour tous les fichiers

__avec une url signée__
```
Client -> Backend (génère juste l'URL) -> Client -> Cloud Storage
```
Le fichier ne passe jamais par le backend.
Résultat:
* moins de CPU
* moins de RAM
* moins de bande passante
* meilleure montée en charge

Elles permettent:
* de garder les objets privés
* de donner un accès limité dans le temps
* d'éviter de faire transiter les fichiers par ton backend
* d'améliorer les performances et la scalabilité du backend
* de limiter l'exposition des identifiants et des droits permanents

On retrouve l'usage des URLs signés dans le cas de:
* téléchargement de documents (fichiers, photos, vidéos, archives)
* upload de documents

Tous les grands fournisseurs de cloud proposent un mécanisme équivalent. Le concept est devenu un standard pour les services de stockage objet.