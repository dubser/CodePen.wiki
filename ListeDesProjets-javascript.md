
***
| Projet       | Status |Sauvegarde |Notes |
|----------|--------|--------|--------|
| Common   | Actif | SurGitHub | Utilisé par PremiersPas|

**Description**

Dans CodePen certains projets utilisent jsdeliver pour inclure utilV1.js
 
Appel sans options (les valeurs par défaut s'appliquent)
const inst_1= new util.dsply("conteneur1");
 Appel avec options
const inst_0= new util.dsply("conteneur", {color :'red', width : '40vw'}); 

 Display crée un affichage a l'intérieur de balises 
 <div id="conteneur"></div> palcées dans le HTML.

 Valeurs utilisées si appel de fonction vide Display();
 Les defauts de la définition sont utilisés pour les 
 paramètres sans defauts les valeurs de l'objet cssVal
 sont utilisées.

 Si un objet vide est transmis a l'appel  Display({});
 alors les valeurs de l'objet cssVal sont utilisées.

 Si un objet non vide est transmis a l'appel  Display({....});

 donc populé par des Display({divId:"conteneur1",width : '81%', height : '76px'});
 Les valeurs non fournies provientront de l'objet cssDef

 inst_0.clrListWin("");
 Deux méthodes sont disponibles avec dsplay soit lister et clrListWin
 lister affiche le tecte dans la fenetre et s'appelle pa ex:
 inst_0.lister("Texte transmis");
 clrListWin vide la fenetre et s'appelle pa ex:
 inst_0.clrListWin("");







***
| Projet       | Status |Sauvegarde |Notes |
|----------|--------|--------|--------|
| Concurrence    | ? | ? | Démos d'étude et essai de l'asynchronisme |

**Description**

Les essais de promise chainée sont fonctionelles, les
essayer avec les boutons du panneau WYSIWYG.

Le 1e bouton TstJson appelle une fonction de promiseJson.js
Les explications sur le code sont données par.....
<https://developer.mozilla.org/fr/docs/Learn_web_development/Extensions/Async_JS/Promises>
Voir les commentaires ajoutés au code de fetchPromise dans promiseJson.js

Le 2e bouton TstCust appelle une fonction de promiseCust.js qui active tstCust()
qui active

ToDO
Le 3e bouton ...... appelle une fonction de ...... qui active .....
et effectue un traitement parallele de plusieurs fonctions et termine
quand toutes sont complétées...

Le 4e bouton ...... appelle une fonction de ...... qui active .....
plusieurs fonctions et effectue un traitement parallele de plusieurs fonctions 
et termine quand l'une est complétée.....

Le 5e bouton ...... effectue des essais avec Async et Await.
***
| Projet       | Status |Sauvegarde |Notes |
|----------|--------|--------|--------|
| Cookies   | Terminé | ? | Intégré a Codepen|
***
| Projet       | Status |Sauvegarde |Notes |
|----------|--------|--------|--------|
| Googlesheet   | ? | ? | ...|
***
| Projet       | Status |Sauvegarde |Notes |
|----------|--------|--------|--------|
| PremiersPas   | Actif | SurGitHub |Intégré a CodePen |
***
**Description**

versions

3 Fév 2015  Intégré note pour live-server
Attention il faut démarrer le serveur Html dans une fenetre
de commande avec:
live-server

31 déc 2014 Intégré module de demo de dsply classe de util
Sauvegardé sur GitHub et Codepen


Ce module est une collection de controles Html5 & Javascript pour
démonstration et donner des examples de code.
 
Créer un panneau de contrôle simple en JavaScript, on peut 
utiliser HTML pour la structure, CSS pour le style, et JavaScript. 
Voici un exemple de base d'un panneau de contrôle avec des boutons, 
des sliders, et des commutateurs etc.
C'est l'endroit pour essayer des objets Html et leur animation JS, 
en en faisant des branches Git.


ToDo

Ajouter boutons radio.

Ajouter fabrique de texte Lorem ipsum
<script....
 src="https://cdn.jsdelivr.net/npm/lorem-ipsum@2.0.4/dist/lorem-ipsum.min.js"></script> <script> // Générer 3 paragraphes de texte Lorem Ipsum const lorem = LoremIpsum({ units: 'paragraphs', paragraphs: 3 }); // Afficher le texte dans un élément HTML avec l'id "my-text" document.getElementById('my-text').textContent = lorem; </script> 
