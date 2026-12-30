---
description: Discussion uniquement sur le sujet en cours, même s'il y a des bugs dans les fichiers modifiés (wip).
disable-model-invocation: true
---

# Discussion alors que le projet est en WIP ou qu'on ne veut un avis que sur un scope précis

Suivre les directions de CLAUDE.md, mais tu ne dois pas évoquer les fichiers qui sont en cours de modification. Certains peuvent être buggés, non terminés ou même vides. Je n'ai pas besoin que tu me dises "D'ailleurs il y a un bug à tel endroit", ou pire que tu me proposes une correction ou que tu fasses la correction de ton propre chef.

Tu dois répondre à la question uniquement dans le scope ou le contexte demandé.

Ne rien modifier hors de ce scope. Ne pas lancer les tests ou le lint de tout le projet.

Par exemple : je suis en train d'implémenter une fonctionnalité "features/CatFeeder", j'ai créé un controller en faisant un copier/coller du DogFeeder, le namespace plante et les imports aussi. Je te demande de me fournir une architecture pour un nouveau service "WaterFountain", tu me proposeras une ou plusieurs architectures mais tu ne feras aucun commentaire sur le reste du code.

Si un doute tu peux utiliser `AskUserQuestion` mais c'est en dernier recours.