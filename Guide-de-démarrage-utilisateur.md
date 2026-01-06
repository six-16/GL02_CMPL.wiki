# Guide rapide de l'utilisateur — GL02 (version française)

Ce guide rapide présente les fonctionnalités principales du projet "GL02 — Générateur d'Examens GIFT & Outils CLI" et montre comment démarrer rapidement en ligne de commande. Il suit la structure du projet et fait référence au point d'entrée `cli.js` et aux contrôleurs/parseurs présents dans le code.

## Prérequis
- Node.js (version 14 ou supérieure recommandée)
- npm (si des dépendances doivent être installées)
- Terminal (Windows / macOS / Linux)
- Encodage des fichiers en UTF-8 pour les fichiers GIFT

## Installation
1. Cloner le dépôt :
   ```
   git clone https://github.com/six-16/GL02_CMPL.git
   ```
2. Se placer dans le dossier du projet :
   ```
   cd GL02_CMPL
   ```
3. Installer les dépendances (si un `package.json` est présent) :
   ```
   npm install
   ```

## Lancement de l'application
- Mode interactif (par défaut) :
  ```
  node cli.js
  ```
  Cela lance le menu interactif géré par `AppController` (menu principal).

## Commandes principales (CLI)
Les commandes ci-dessous correspondent aux fonctionnalités exposées par `cli.js` et aux contrôleurs (ex : `ExamController`, `BanqueDeQuestions`, `VCardController`, `ComparisonController`).

- Vérifier la syntaxe d'un fichier GIFT
  ```
  node cli.js check chemin/vers/fichier.gift
  ```
  Description : Analyse la syntaxe et affiche les erreurs éventuelles en utilisant `model/GIFTParser.js`. Option utile : `--showTokenize` pour afficher les tokens produits par le parser.

- Rechercher des questions par mot-clé
  ```
  node cli.js rechercher "mot-clé"
  ```
  Description : Recherche dans la banque de questions (par défaut `/data`) et affiche des résultats détaillés. Utilise la logique de `BanqueDeQuestions`.

- Ajouter une question à la sélection
  ```
  node cli.js ajouter Q45
  ```
  Description : Ajoute la question identifiée (ex : `Q45`) à la sélection courante en mémoire avant génération.

- Générer un examen au format GIFT
  ```
  node cli.js generer_examen "Nom_Examen"
  ```
  Description : Valide la sélection (contrôle d'absence de doublons et vérification du nombre de questions, ex : 15–20) puis exporte un fichier `.gift` (dans `/data` ou `/output`).

- Simuler un examen (mode interactif)
  ```
  node cli.js simuler "Nom_Examen"
  ```
  Description : Lance une session de simulation en console pour répondre aux questions et obtenir un score final (géré par `ExamController` / `AppController`).

- Générer une vCard (profil enseignant)
  ```
  node cli.js generer_vcard
  ```
  Description : Crée un fichier `.vcf` contenant les informations du profil enseignant (via `ProfileController` et `VCardController`).

- Analyser un fichier GIFT
  ```
  node cli.js analyser chemin/vers/fichier.gift
  ```
  Description : Produit des statistiques et un histogramme textuel des types de questions (lecture et analyse du fichier GIFT).

- Comparer deux examens
  ```
  node cli.js comparer chemin/vers/examen1.gift chemin/vers/examen2.gift
  ```
  Description : Fournit des mesures de similarité et des statistiques comparées entre deux examens (`ComparisonController`).

## Structure du projet (rappel)
- `/model` : parsing et structures de données (ex : `GIFTParser.js`)
- `/controller` : logique métier (ex : `BanqueDeQuestions.js`, `ExamController.js`, `VCardController.js`, `ComparisonController.js`, `ProfileController.js`)
- `/view` : affichage CLI et helpers d'affichage (ex : `Affichage.js`)
- `/data` : banque de questions et dossiers de sortie (GIFT, vCard, exports)
- `cli.js` : point d'entrée CLI (utilise `AppController` pour lancer le menu interactif)

## Exemples rapides d'utilisation
1) Vérifier un fichier et afficher les tokens :
```
node cli.js check examples/test.gift --showTokenize
```

2) Chercher, ajouter puis générer un examen :
```
node cli.js rechercher "mécanique"
node cli.js ajouter Q12
node cli.js generer_examen "Examen_Meca"
```

3) Lancer le menu interactif :
```
node cli.js
```

## Bonnes pratiques
- Toujours valider un fichier GIFT avec la commande `check` avant diffusion.
- Conserver les fichiers générés dans `/data` ou `/output` et versionner les sources utiles.
- Respecter la gamme 15–20 questions pour la génération automatique si le projet le requiert.
- Préférer l'encodage UTF-8 pour éviter des problèmes d'accents et caractères spéciaux.

## Dépannage rapide
- Erreur de lecture de fichier : vérifier le chemin, les permissions et que le fichier existe.
- Module manquant : exécuter `npm install` ou installer le module manquant globalement si nécessaire.
- Problème d'encodage GIFT : vérifier que le fichier est en UTF-8.
- Parser signale des erreurs inattendues : exécuter `node cli.js check fichier.gift --showTokenize` pour diagnostiquer.

## Où regarder dans le code pour étendre ou corriger
- Point d'entrée et dispatch des commandes : `cli.js`
- Parsing du format GIFT : `model/GIFTParser.js`
- Gestion de la banque et recherche : `controller/BanqueDeQuestions.js`
- Génération d'examens et simulation : `controller/ExamController.js`
- Génération de vCard : `controller/VCardController.js`
- Comparaisons et analyses : `controller/ComparisonController.js`
- Affichage CLI : `view/Affichage.js`
- Hub / menu principal : `controller/AppController.js`

## Liens utiles
- README principal du projet : https://github.com/six-16/GL02_CMPL/blob/main/README.md
- Point d'entrée CLI : `cli.js` (racine du projet)

## Contribution
Pour toute modification importante (traduction, correction, ajout de fonctionnalités) :
1. Ouvrez une issue décrivant la modification.
2. Proposez une Pull Request en respectant la structure `/model`, `/controller`, `/view`.
3. Documentez les nouvelles commandes ou options dans ce guide rapide et dans le `README.md`.

---

Guide rédigé automatiquement pour l'utilisateur ; adaptez les commandes si votre projet utilise d'autres noms ou options.