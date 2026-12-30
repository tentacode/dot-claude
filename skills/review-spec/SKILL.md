---
description: Relit une spec de specs/ via son numéro, pose des questions une par une, puis la réécrit après validation. Ensuite : /plan-spec. Ex. : /review-spec 05
argument-hint: [numero-spec]
disable-model-invocation: true
---

# Revue de spec `$0`

Tout en français, sauf si le `CLAUDE.md` du projet dit autrement.

## 1. Trouver la spec

`specs/$0_*.md` (essayer aussi `0$0` si un seul chiffre), ou `specs-claude/`. Sans numéro : le prendre en tête du nom de la branche git, sinon demander. Ne pas deviner.

## 2. Relire

La spec, `CLAUDE.md`, la doc d'architecture si présente, et au besoin les specs liées (références, dépendances, `draft_*`) et le code concerné.

## 3. Questionner, puis s'arrêter

- Une question par message (`AskUserQuestion`), attendre la réponse.
- Ne pas demander ce qui est déjà tranché (spec, `CLAUDE.md`, mémoire), sauf ambiguïté forte ou doc suspecte.
- Couvrir : questions ouvertes de la spec, choix techniques à trancher ou à challenger (mais suivre mes choix), ambiguïtés, manques, contradictions, cas limites et erreurs, besoins QA.
- À la fin : résumer les modifications prévues et attendre ma validation explicite. Nouvelles questions ou refus → les poser, resoumettre le résumé.

## 4. Réécrire la spec

- En place, dans la langue du projet, en gardant sa structure (cases à cocher comprises).
- Toutes les décisions dans une section `## Décisions`, et seulement là.
- Rien qui n'ait été discuté ou validé.
- Finir par un court résumé des changements et rappeler `/plan-spec <numéro>`.
