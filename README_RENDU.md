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

**Trajet d’une requête**

Route et droits → contrôleur → service → repository → SQLite

| Partie | Comment ça marche |
| --- | --- |
| Accès | `requireAuth` vérifie le jeton → `requireRole` réserve les deux routes aux employés et aux admins. Jeton absent ou invalide → `401`. Étudiant → `403`. |
| Changer le statut | `PATCH /api/commandes/:id/statut` → identifiant dans l’URL, champ `statut` seul dans le JSON → le service valide les données et l’étape suivante → mise à jour dans SQLite → `200` avec la commande complète. |
| Afficher la file | `GET /api/commandes/a-preparer` → SQLite filtre `en_attente` et `en_preparation`, puis trie par `id` croissant → le repository renvoie les commandes au format habituel. File vide → `[]`. |
| Lire et écrire en base | Le repository passe les identifiants et les statuts aux requêtes SQL avec des paramètres `?`. Le `PATCH` modifie seulement la colonne `statut`. |
| Vérifier le résultat | Tests HTTP sur une base SQLite temporaire. Une seconde connexion relit le statut enregistré. |

**Ordre des statuts dans le service**

`en_attente` → `en_preparation` → `prete` → `livree`. Le service utilise les valeurs de `StatutCommande`. Saut, retour ou répétition → `409`.

## Difficultés

Le point délicat, c’est quand deux personnes demandent le même changement en même temps. La lecture et la mise à jour se font dans une seule transaction SQLite. La deuxième demande voit donc le statut à jour et reçoit `409` si elle répète la même étape.

## Limites

Le parcours s’arrête à `livree`. L’annulation est hors du TP.

## Usage de l’IA

Codex m'a aidé à comprendre le TP en m'expliquant ce qui était attendu, codex m'a aussi guidé dans la compréhension des tâches à réaliser et à rédiger le document
