GL02_CMPL — Guide de démarrage (Utilisateur & Développeur)
Présentation

Ce guide explique comment installer, lancer et utiliser le logiciel et comment configurer un environnement de développement (pour contributeurs/développeurs).

Remarque : certaines commandes utilisent Node.js/NPM. Si votre projet utilise yarn, remplacez npm par yarn et npm run <script> par yarn <script>.

Table des matières
Prérequis
Installation (tous OS)
Lancement (utilisateur non technique)
Mode production / exécutable
Mode développement (facultatif)
Principales fonctions du logiciel (illustrations & exemples d'utilisation)
Configuration (fichiers, variables d'environnement)
Développement & contribution
Scripts utiles
Tests / Lint / Debug
Captures d'écran (où mettre les images)
Dépannage courant
FAQ
Contribuer / Contacts
Prérequis
Git (pour cloner le dépôt)
Node.js (version recommandée : 16.x ou 18.x — adapter selon le projet)
npm (inclus avec Node.js) ou yarn
Navigateur récent (si application web)
(Facultatif) Visual Studio Code ou autre éditeur pour le développement
Vérifiez l'installation :

Node.js / npm :
macOS / Linux :
node --version
npm --version
Windows (PowerShell) :
node --version
npm --version
Installation (tous OS)
Cloner le dépôt

macOS / Linux / Git Bash / PowerShell :
Code
git clone https://github.com/six-16/GL02_CMPL.git
cd GL02_CMPL
Installer les dépendances

avec npm :
Code
npm install
ou avec yarn :
Code
yarn
(Facultatif) Créer un fichier de configuration .env à la racine (voir section Configuration).

Lancement — Utilisateur non technique
Mode "exécution simple" (si le projet propose un script start)
Lancer en local :

Code
npm start
ou

Code
node ./dist/index.js
— en fonction de l'architecture du projet.

Accéder à l'application :

Si c'est une application web : ouvrez http://localhost:3000/ (ou le port indiqué dans la sortie console).
Si c'est une CLI : utilisez la commande documentée (ex. node cli.js <options> ou un binaire fourni).
Mode développement (hot-reload)
Lancer le serveur en mode développement (avec nodemon ou équivalent) :
Code
npm run dev
Avantages : rechargement automatique lors de changements de fichiers, log de debug.
Principales fonctions du logiciel (illustrations & exemples)
Ci-dessous des flux d'utilisation génériques. Remplacez les noms de commandes, options et chemins par ceux réels du projet.

Importer un fichier / charger des données

Via l'interface web : bouton "Importer" → sélectionnez le fichier .csv / .json.
Via la CLI :
Code
node cli.js import --file ./data/exemple.csv
Lancer une analyse / un traitement

Interface : cliquez sur "Analyser" puis attendez la progression.
CLI :
Code
node cli.js analyze --input ./data/exemple.csv --output ./results/
Visualiser les résultats

Interface web : tableau / graphiques dans l'onglet "Résultats".
Export :
Code
node cli.js export --format pdf --dest ./exports/report.pdf
Exporter / sauvegarder

Bouton "Exporter" ou :
Code
node cli.js export --format json --dest ./exports/output.json
Paramétrage utilisateur

Menu "Paramètres" dans l'interface : configurez les options (langue, seuils, préférences).
Fichier de config : config/default.json ou .env (voir section Config).
Si le projet possède des fonctionnalités particulières (ex. authentification, connexion API, synchronisation), ajoutez ici un sous-texte décrivant le flux utilisateur avec captures d'écran.

Configuration (fichiers & variables)
Fichiers courants :

.env — variables d'environnement (ne pas committer)
config/*.json — paramètres statiques
Exemple minimal .env (à adapter) :

Code
PORT=3000
NODE_ENV=development
API_KEY=changeme
DATABASE_URL=sqlite://./data/db.sqlite
Conseil : ne pas commiter les secrets dans le repo. Utilisez .env.example pour montrer les clés attendues :

Code
# .env.example
PORT=3000
NODE_ENV=development
API_KEY=
DATABASE_URL=
Développement & contribution
Scripts npm utiles (exemples)
Installer : npm install
Lancer (prod) : npm start
Lancer (dev) : npm run dev
Tests : npm test
Linter : npm run lint
Build : npm run build
(Adaptez ce tableau aux scripts présents dans package.json.)

Exécuter les tests
Code
npm test
Pour exécuter un test précis (Jest) :
Code
npx jest path/to/testfile.test.js -t "nom du test"
Lint et formatage
Vérifier le lint :
Code
npm run lint
Corriger automatiquement (si configuré) :
Code
npm run lint:fix
Debug
En dev : utilisez console.log ou le debugger de VSCode.
Exemple de configuration launch.json (VSCode) pour Node :
JSON
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Launch Program",
      "program": "${workspaceFolder}/src/index.js",
      "cwd": "${workspaceFolder}"
    }
  ]
}
Bonnes pratiques pour contribution
Fork -> clone -> nouvelle branche descriptive (feat/nom ou fix/nom)
Commits atomiques et messages clairs.
Tests pour nouvelles fonctionnalités.
Ouvrir une Pull Request (PR) décrivant le changement et incluant captures / étapes de test.
Captures d'écran
Placez vos captures d'écran dans /docs/images/ ou /wiki/images/ et insérez-les comme suit :

Markdown
![Accueil de GL02_CMPL](docs/images/home.png)
Exemple de captures à inclure :

Écran d'accueil
Écran d'import
Visualisation des résultats
Formulaire de configuration
(Replacez les images par des captures réelles et mettez à jour les chemins.)

Dépannage courant
Erreur "node: command not found"

Installez Node.js depuis nodejs.org ou utilisez nvm (recommandé).
Port déjà utilisé

Modifier PORT dans .env ou fermer l'application qui occupe le port :
macOS / Linux :
Code
lsof -i :3000
kill <PID>
Windows (PowerShell) :
Code
netstat -ano | findstr :3000
taskkill /PID <PID> /F
Problèmes d'installation de dépendances

Supprimez node_modules et package-lock.json puis réinstallez :
Code
rm -rf node_modules package-lock.json
npm install
Tests qui échouent localement

Vérifiez la version de Node, la base de données de test, et les variables d'environnement.
FAQ rapide
Q — Quel port l'application utilise-t-elle ? R — Par défaut : 3000 (modifiable via PORT dans .env).

Q — Où signaler un bug ? R — Ouvrez une issue dans le dépôt GitHub (ou contacter les mainteneurs listés dans le fichier README).

Q — Comment ajouter une nouvelle fonctionnalité ? R — Forkez, créez une branche, implémentez la fonctionnalité, ajoutez des tests et ouvrez une PR.

Exemple de scénario complet (utilisateur)
Cloner et installer :
Code
git clone https://github.com/six-16/GL02_CMPL.git
cd GL02_CMPL
npm install
Créer .env à partir de .env.example et ajuster :
Code
cp .env.example .env
