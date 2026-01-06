# Guide du développeur — Projet GL02_CMPL

> Ce guide est destiné aux personnes qui prendront en charge la maintenance du code source après l'équipe actuelle. Il décrit l'organisation du code, les points d'entrée, les conventions, et les directions d'évolution à court/moyen terme. Rédigé en français.

## 1. Objectif et périmètre
Ce dépôt (TP11 — GL02_CMPL) contient une application JavaScript orientée CLI qui manipule des fichiers de contacts (format VCF) et expose une interface ligne de commande (`cli.js`). Le guide ci‑dessous couvre :
- l'arborescence du projet et le rôle des fichiers/répertoires,
- comment comprendre et faire évoluer le code existant,
- pratiques recommandées pour la maintenance et les évolutions proches.

## 2. Arborescence et rôle des éléments (suivant le dépôt actuel)
Racine du dépôt :
- `.gitignore` — fichiers à ignorer par Git.
- `README.md` — documentation générale du projet (usage, installation).
- `package.json` / `package-lock.json` — dépendances et scripts npm.
- `cli.js` — point d'entrée principal : interface en ligne de commande (lecture des arguments, orchestration).
- `*.vcf` (ex. `ccs_cs.vcf`, `claire_dupond.vcf`) — jeux d'exemples/données utilisés par le projet.
- Répertoires vides (structure prévue) :
  - `controller/` — contrôleurs : logique de haut niveau qui orchestre les opérations (par ex. orchestrer lecture, traitement, écriture).
  - `model/` — modèles : représentation des entités (contact, liste de contacts), fonctions de parsing/validation.
  - `view/` — sortie / formatage : fonctions pour rendre les résultats (texte CLI, tableaux, export).
  - `data/` — données d'exemples ou fixtures.

Remarque : aujourd'hui `controller/`, `model/`, `view/`, `data/` existent comme dossiers (potentiellement vides). Le code est concentré dans `cli.js` ; la maintenance consistera principalement à extraire et organiser le code dans ces dossiers pour améliorer la lisibilité et la testabilité.

## 3. Point d'entrée : cli.js
- `cli.js` est le fichier à lire en priorité. Il parse les arguments (options, chemins de fichiers), charge des fichiers VCF et déclenche les traitements.
- Pour maintenir ou étendre :
  - Extraire la logique de parsing des arguments dans un module `controller/cliController.js`.
  - Extraire les opérations sur les VCF dans `model/vcfParser.js` ou `model/contactModel.js`.
  - Extraire le formatage d'affichage dans `view/formatter.js`.

But : conservez `cli.js` comme façe publique de l'application (thin wrapper) — il ne devrait qu'appeler des fonctions exportées par les modules.

## 4. Conventions de code et style
- Langage : JavaScript (ES6+). Respecter les bonnes pratiques modernes (const/let, arrow functions, modules `require` / `module.exports` ou `import`/`export` si migration vers ES modules).
- Format : 2 espaces pour l'indentation (ou suivant `.editorconfig` / conventions d'équipe).
- Nommage :
  - Fichiers : camelCase ou kebab-case cohérent (ex. `vcfParser.js` ou `vcf-parser.js`).
  - Fonctions : camelCase.
  - Classes : PascalCase.
- Documentation : commenter les fonctions exportées avec JSDoc pour faciliter la génération de documentation ou la lecture.
- Tests : écrire des tests unitaires pour chaque module extrait (`model`, `controller`, `view`). Utiliser un framework populaire (Jest, Mocha) si ajout possible.

## 5. Scripts & dépendances
- Voir `package.json` pour scripts disponibles. Si aucun script de test n'existe, ajouter :
  - `test`: commande pour lancer le runner de tests.
  - `lint`: commande pour exécuter eslint (si ajouté).
- Garder `package-lock.json` pour la reproductibilité des installations.

## 6. Stratégie de refactorisation (priorités court terme)
1. Lire `cli.js` pour identifier responsabilités distinctes (parsing args, lecture fichiers, parsing VCF, traitement, affichage).
2. Créer une API interne modulaire :
   - `model/vcfParser.js` — parseur de fichiers VCF -> renvoie objets Contact.
   - `model/contact.js` — définition de l'entité Contact + validation.
   - `controller/runner.js` — logique d'orchestration (ex. charger fichiers, appliquer filtres, générer rapports).
   - `view/consoleRenderer.js` — fonctions d'affichage pour la CLI.
3. Ajouter tests unitaires pour chaque module extrait.
4. Mettre en place CI basique (GitHub Actions) pour exécuter tests et linter sur chaque PR.
5. Ajouter documentation dans le wiki (guide développeur — cette page) et un CHANGELOG.

## 7. Direction d'évolution (prochaine période)
- Modularisation complète du code (décrit ci‑dessus) pour faciliter contributions futures.
- Ajouter une couche d'API (ex. REST ou microservice) si besoin d'une interface web.
- Migration progressive vers TypeScript si le projet grossit (améliore sécurité types, autocomplétion).
- Ajouter la gestion avancée des VCF (support plus exhaustif des propriétés VCF, encodages).
- Ajouter des tests d'intégration (scénarios CLI) et des tests de bout en bout.
- Packaging : fournir un binaire npm (shebang + bin dans package.json) si diffusion prévue.

## 8. Bonnes pratiques pour contributions & maintenance
- Branching :
  - `main` (ou `master`) : code prêt pour exécution / démonstration.
  - Branches de fonctionnalité : `feat/<description>` — PR vers `main`.
  - Corrections : `fix/<description>`.
- Pull requests :
  - Décrire l'objectif, le design, et les tests ajoutés.
  - Lancer CI (tests + lint) sur la PR.
- Revue de code : vérifier séparation des responsabilités et couverture par tests.
- Releases : tagger les versions sémantiquement (semver).

## 9. Débogage et diagnostic
- Pour reproduire : exécuter `node cli.js <options> <fichier.vcf>`.
- Ajouter des logs clairs (console.debug/info/error). Prévoir un mode `--verbose` pour la CLI.
- En cas d'erreur de parsing : capturer et fournir un message expliquant la ligne/entrée fautive.

## 10. Liste rapide d'actions recommandées pour la prise en main
1. Cloner le dépôt, exécuter `npm install`.
2. Lire `cli.js` pour comprendre le flux principal.
3. Extraire et commiter petits modules `model/vcfParser.js` et `view/consoleRenderer.js` (tests associés).
4. Ajouter un script `npm test` et un CI minimal.
5. Documenter chaque module dans le dossier `controller/` et `model/`.

## 11. Contacts & références
- Consulter le `README.md` à la racine pour les informations utilisateurs.
- Pour contexte ou questions sur l'implémentation actuelle, se référer aux commentaires existants dans `cli.js` ou contacter l'équipe auteur du TP (historique des commits / auteurs dans Git).

---

Annexe : suggestions de nommage de fichiers à créer lors de la refactorisation
- controller/runner.js
- controller/cliController.js
- model/vcfParser.js
- model/contact.js
- view/consoleRenderer.js
- data/ (exemples .vcf)
- tests/unit/*.test.js

Merci de me dire si je dois :
- ajouter ce fichier directement au wiki du dépôt (je peux le pousser sur le wiki), ou
- créer le fichier `docs/Developer-Guide.md` dans le dépôt principal à la place.