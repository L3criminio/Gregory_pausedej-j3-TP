# PauseDéj — Rendu J3

## Installation

Dans le dossier qui contient `package.json`, utiliser Node.js 24 ou une version compatible, puis lancer `npm install`. Copier `.env.example` vers `.env` et remplacer `JWT_SECRET` par la valeur générée avec cette commande.

```sh
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Lancer `npm run db:init`, puis `npm run dev`. L’API écoute par défaut sur le port 3002. Le `README.md` indique comment créer un compte du personnel avec `npm run staff:create`.

## Étapes et choix

1. **Changer le statut.** `PATCH /api/commandes/:id/statut` permet au personnel de signaler où en est une commande. Le service vérifie que le statut demandé est l’étape suivante dans `en_attente → en_preparation → prete → livree`. Le repository enregistre le changement en SQLite. Le stock est géré lors de la création de la commande.
2. **Afficher la file.** `GET /api/commandes/a-preparer` permet au personnel de voir les commandes qui nécessitent encore du travail. SQLite filtre les commandes en attente ou en préparation et les trie par identifiant croissant. Le repository réutilise le format des commandes existantes.
3. **Vérifier le parcours.** `npm test` utilise des bases temporaires et couvre les transitions, le refus d’un saut, les droits, la persistance et la file. Pour les essais manuels, utiliser `requests.http` pour obtenir les jetons et créer une commande, puis suivre `requests_TP.http` de haut en bas dans une copie locale `requests.local.http`.

## Difficultés et limites

Deux demandes rapprochées peuvent viser la même commande. La transaction SQLite immédiate regroupe la lecture, la vérification et l’écriture, ce qui oblige chaque changement à partir du statut enregistré. Le parcours du TP s’arrête à `livree` et exclut l’annulation.

## Usage de l’IA

ChatGPT a aidé à comprendre le projet et a rédigé les ajouts au code, les tests, les requêtes et ce document. La vérification a été faite avec `npm test`.
