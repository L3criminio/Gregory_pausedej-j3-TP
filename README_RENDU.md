# PauseDéj — Rendu J3

## Installation

Dans le dossier qui contient `package.json`, utiliser Node.js 24 ou une version compatible, puis lancer `npm install`. Copier `.env.example` vers `.env` et remplacer `JWT_SECRET` par la valeur générée avec cette commande.

```sh
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Lancer `npm run db:init`, puis `npm run dev`. L’API écoute par défaut sur le port 3002. Le `README.md` indique comment créer un compte du personnel avec `npm run staff:create`. Lancer `npm test` pour vérifier le projet.

## Choix techniques

Les routes réutilisent les droits du personnel. Le service des commandes vérifie les transitions et le repository utilise des requêtes SQL paramétrées. Les tests utilisent une base SQLite temporaire.

## Difficultés

Deux demandes rapprochées peuvent viser la même commande. Une transaction SQLite regroupe la lecture du statut, la vérification de la transition et son enregistrement.

## Limites

Le parcours se termine à `livree`. L’annulation est hors du périmètre du TP.

## Usage de l’IA

ChatGPT a aidé à comprendre le projet et a rédigé les ajouts au code, les tests, les requêtes et la documentation. La vérification a été faite avec `npm test`.
