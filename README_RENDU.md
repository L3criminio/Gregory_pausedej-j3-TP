# PauseDéj — Rendu J3

## Installation

Avec Node.js 24 ou 26, ouvre un terminal dans le dossier du projet et lance `npm install`. Mets le fichier `.env` fourni à côté de `package.json`. Si tu pars de `.env.example`, copie-le sous le nom `.env` et remplace `JWT_SECRET` par la valeur générée avec cette commande.

```sh
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

```sh
npm run db:init
npm run dev
```

L’API tourne sur `http://localhost:3002`. Le `README.md` explique comment créer un compte du personnel pour essayer les requêtes de `requests_TP.http`. Pour lancer les tests, tape `npm test` dans un autre terminal.

## Choix techniques

- **Accès.** Les deux routes réutilisent les vérifications déjà en place. Le middleware vérifie le jeton, puis réserve l’accès aux employés et aux administrateurs.
- **Changement de statut.** Sur `PATCH /api/commandes/:id/statut`, le contrôleur transmet l’identifiant de la commande et le JSON au service. Le service utilise `StatutCommande` pour vérifier que la demande suit bien l’ordre `en_attente → en_preparation → prete → livree`. Le repository enregistre le statut dans SQLite et la route renvoie la commande complète.
- **File de préparation.** Sur `GET /api/commandes/a-preparer`, le repository sélectionne les commandes `en_attente` et `en_preparation` par identifiant croissant. Il réutilise la lecture des commandes pour garder le même format JSON. Une file vide renvoie `[]`.

Les requêtes SQL utilisent des paramètres `?` pour passer les valeurs, comme les identifiants et les statuts. Les tests tournent sur une base SQLite temporaire et relisent le statut après une mise à jour.

## Difficultés

Le point délicat, c’est quand deux personnes demandent le même changement en même temps. La lecture et la mise à jour se font dans une seule transaction SQLite. La deuxième demande voit donc le statut à jour et reçoit `409` si elle répète la même étape.

## Limites

Le parcours s’arrête à `livree`. L’annulation est hors du TP.

## Usage de l’IA

J’ai utilisé Codex pour comprendre l’exercice et générer les ajouts au code, les tests, les requêtes d’exemple et la documentation. Les 9 tests passent avec `npm test`.
