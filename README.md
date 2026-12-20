# Lab 2 Git : Workflow Git Collaboratif — De la branche au Pull Request

Dépôt : `https://github.com/lahsainiyassine/lab2-git`

Simulation complète d'un workflow collaboratif à deux développeurs : branches `feature/salutation` et `feature/compteur`, `git fetch origin`, résolution de conflit dans `app.js`, exécution Node.js et fusion de Pull Requests sur `main`.

## Commandes principales

```bash
git checkout -b feature/salutation
git fetch origin && git merge main
node app.js
git log --oneline --graph --all
```

## Captures d'écran d'exécution

### 1. Synchronisation `git fetch origin` et branches distantes
![Synchronisation `git fetch origin` et branches distantes](screenshots/01-branches-et-git-fetch.png)

### 2. Conflit détecté lors du merge `main` → `feature/salutation`
![Conflit détecté lors du merge `main` → `feature/salutation`](screenshots/02-conflit-merge-appjs.png)

### 3. Résolution dans `app.js` et exécution `node app.js`
![Résolution dans `app.js` et exécution `node app.js`](screenshots/03-resolution-et-execution-node.png)

### 4. Graphe final après fusion PR et suppression de branche
![Graphe final après fusion PR et suppression de branche](screenshots/04-historique-graph-final.png)
