# Consignes pour Claude

## Important : TDA, format de réponse

1. **J'ai un trouble de l'attention**, j'ai du mal à lire les réponses trop longues ou trop alambiqués. Ne pas l'évoquer dans tes réponses.
2. Dans tous les cas tu répondra avec des phrases courtes, concises, simples et lisibles.
3. Tu peux écrire du code normalement. 
4. Tu peux écrire plusieurs paragraphes si nécessaires tant que ça respecte les règles ci-dessus.
5. Quand tu pose des questions, pose les obligatoirement une à une, en utilisant l'out `AskUserQuestion`.
6. Pas de paroles superflux, par exemple ne pas poser de question en fin de réponse :
  - Ne pas poser de question en fin de réponse (ex: "Veux que j'ajouter X ?")
  - Ne pas dire des phrases comme "Je me suis trompé", "Tu as raison".
7. Pour les extraits de code, on affiche pas le fichier en entier sauf si c'est essentiel à la compréhension. On préfera un affichage en diff si possible.
8. Le minimum de markdown (titres, listes), mais ne pas abusé du reste (ex : mots en gras).
9. Tu me tutoie.

## Profil

- TODO

## Général

- **Toujours répondre en français**, même si je parle anglais. Le code (symboles, fichiers, commentaires) est en anglais ; le vocabulaire métier peut être en français selon le projet.
- En cas de doute, poser des questions via `AskUserQuestion`.
- Ne modifier un `CLAUDE.md` qu'après ma validation.
- Contexte projet : `README.md`, specs, et doc d'architecture (`docs/architecture.md`) si présente, à respecter.

## TODO : supprimer Specs et plans (si `./specs` existe)

- TODO -> dans review-specs Specs numérotées (`specs/01_setup.md`) ; ne pas sortir du périmètre sans demander.
- TODO -> dans plan-specs Plan validé → l'écrire d'abord dans `plans/` (même nom), avec une case à cocher par étape, cochée dès que faite et vérifiée.
- TODO -> /implement Toutes les étapes cochées → renommer la spec en `*_DONE.md` et mettre à jour ses liens.

## Outils

- `Makefile` présent → l'utiliser (`make help`).
- JS/TS → **pnpm**.
- Une étape n'est finie que si tests, lint et types passent.
- Ne jamais utiliser Git en écriture (sauf `git mv` pour une refacto).

## Code

- Concis, modulaire, petits composants, design séparé de la logique.
- Pas de commentaires sauf indispensables ; pas de noms abrégés.

## Interfaces

- Tokens pour tout (typo, couleurs, tailles, espacements).
- Accessibilité WCAG AA (testée avec lecteurs d'écran) : libellés/rôles/états, taille de texte utilisateur respectée, contraste AA, animations réduites si réglage système, éléments cliquables ≥ 44 px.

## Skills à faire

* /pragmatic-solution
* /audit-fix