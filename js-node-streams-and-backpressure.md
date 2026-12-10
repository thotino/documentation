# Usage des streams de lecture et d'écriture en Node.js
:warning: Je parle ici des streams spécifiques Node et pas des web streams plus modernes.
## Introduction aux streams Node.js
Travailler avec de gros volumes de données est à double tranchant: c'est indispensable mais cela engendre souvent des goulots d'étranglement ou des épuisements de mémoire RAM.
Contrairement à l'approche traditionnelle qui charge l'intégralité d'un fichier en mémoire, les streams traitent les données de façon incrémentale, morceau par morceau (chunks).

Les streams de Node.js héritent de la classe `EventEmitter`: ils émettent et réagissent à des évènements.
Avantages majeurs des streams:
* **Efficacité mémoire**: conso minimale de RAM, peu importe la taille du fichier d'origine.
* **Faible latence**: le traitement de la donnée commence dès la réception du premier fragment, sans attendre la fin du téléchargement complet.
* **Scalabilité en temps réel**: idéal pour traiter des flux vidéo ou des transmissions réseau continues

## Le mécanisme de contre-pression (backpressure)
La contre-pression est un mécanisme de régulation crucial entre un producteur (source) et un consommateur (destination). Elle empêche le producteur de submerger le consommateur si ce dernier traite les données plus lentement, évitant les pertes de données ou les crashs de l'application.
Le contrôle du flux repose sur la propriété interne `highWaterMark`, qui définit le seuil maximal que le tampon interne (internal buffer) peut contenir avant de suspendre la lecture et l'écriture. On retrouve ce paramètre dans la signature des méthodes [fs.createWriteStream()](https://nodejs.org/docs/latest/api/fs.html#fscreatewritestreampath-options) et [fs.createReadStream()](https://nodejs.org/docs/latest/api/fs.html#fscreatereadstreampath-options).

La régulation s'effectue selon le cycle suivant:
1. Production de données: Le producteur (flux de lecture) génère des données et remplit le buffer interne du stream
2. Mise en mémoire tampon: Si le volume de données atteint la limite fixée par `highWaterMark`, le stream interrompt temporairement la lecture de la source.
3. Consommation et reprise: Le consommateur traite les données du tampon. Dès que le niveau de remplissage repasse sous le seuil `highWaterMark`, la lecture de la source reprend automatiquement.

## Les flux de lecture (Readable streams)
Un flux [stream.Readable](https://nodejs.org/docs/latest/api/stream.html#class-streamreadable) sert à lire séquentiellement une source de données.
### Les évènements clés
* 'data': se déclenche dès qu'un fragment de données est disponible
* 'readable': permet un contrôle manuel et plus granulaire sur le moment où les données sont récupérés du buffer
* 'end': émis lorsqu'il n'y a plus aucune donnée à lire
<!-- TODO: approfndir la diff entre data et readable -->
### Exemples

## Les itérateurs asynchrones
Les itérateurs asynchrones sont la recommandation standard pour manipuler les streams. Ils sont plus simples à comprendre et à utiliser que l'ancienne architecture évènementielle. Grâce à la syntaxe `for await...of`, la contre-pression est gérée de manière naturelle et transparente.

Exemple pour transformer un générateur asynchrone en readable stream.
```js
import { Readable } from 'stream';
import { setTimeout as sleep } from 'timers/promises';

async function* generate() {
  yield 'hello';
  await sleep(10); // Simule une latence réseau ou BDD
  yield ' ';
  await sleep(10);
  yield 'world';
}

// Conversion du générateur en stream
Readable.from(generate()).on('data', chunk => console.log(chunk));
// Sortie : hello, puis un espace, puis world
```
Exemple pour consommer des readable streams avec des itérateurs asynchrones.
```js
(async function() {
  for await (const chunk of readable) {
    console.log(chunk);
  }
})();

```
## Les flux d'écriture (writable streams)
Un flux `Writable` sert à écrire des données de manière séquentielle vers une destination (fichier, socket, réponse HTTP).

Méthodes clés:
* `.write(chunk)`: écrit le morceau de données dans la destination. Renvoit `false` si le tampon de destination est plein (le producteur doit arrêter d'écrire)
* `.end(chunk)`: finalise l'écriture, flush les dernières données et ferme le flux

Evènements clés:
* 'drain': c'est l'évènement de régulation. Il est émis dès que le tampon s'est vidé en dessous du seuil `highWaterMark`. Il indique au producteur que l'écriture peut reprendre.
* 'finish': c'est l'évènement émis lors de l'appel à `.end()`.
* 'close': émis lorsque le flux et ses ressources associées sont complètement fermés
* 'error': déclenché si une erreur survient lors de la phase décriture ou du transfert de données
  
## Gestion des erreurs et liaisons (piping)
Lier des flux entre eux est une pratique courante, mais elle comporte des pièges, notamment en ce qui concerne la propagation des erreurs.
### Le chaînage classique
```js
const fs = require('fs');
const { Transform } = require('stream');

const upper = new Transform({
  transform: function (data, enc, cb) {
    this.push(data.toString().toUpperCase());
    cb();
  }
});

fs.createReadStream(__filename)
  .pipe(upper)
  .pipe(process.stdout); // Une erreur à n'importe quelle étape peut briser le flux sans être interceptée.
```
### La solution moderne et sécurisée
```js
import fs from 'fs';
import { pipeline } from 'stream/promises';

try {
  await pipeline(
    fs.createReadStream(import.meta.filename),
    // Utilisation d'un générateur asynchrone pour la transformation
    async function* (source) {
      for await (let chunk of source) {
        yield chunk.toString().toUpperCase();
      }
    },
    process.stdout
  );
  console.log('Pipeline exécuté avec succès !');
} catch (err) {
  console.error('Échec du pipeline :', err); // Toutes les erreurs de la chaîne sont capturées ici
}
```
Sources: 
* [Le guide de Matteo Colina](https://blog.platformatic.dev/a-guide-to-reading-and-writing-nodejs-streams)