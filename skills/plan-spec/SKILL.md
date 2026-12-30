---
description: Écrit dans plans/ le plan d'implémentation d'une spec de specs/ (déjà revue avec /review-spec), sans rien implémenter. Ex. /plan-spec 05
argument-hint: [numero-spec]
disable-model-invocation: true
---

# Plan de la spec `$0`

Tout en français, sauf si le `CLAUDE.md` du projet dit autrement.

## 1. Trouver la spec

`specs/$0_*.md` (essayer aussi `0$0` si un seul chiffre), ou `specs-claude/`. Sans numéro : le prendre en tête du nom de la branche git, sinon demander. Ne pas deviner.

## 2. Relire

- La spec, surtout `## Décisions`. Questions ouvertes bloquantes → les signaler et proposer `/review-spec $0`, sans trancher.
- `CLAUDE.md`, la doc d'architecture si présente, le code concerné et les specs dont elle dépend.
- Le plan précédent dans `plans/` (ou `plans-claude/`) s'il existe, pour en reprendre le ton et le niveau de détail.

## 3. Écrire le plan

- `plans/` + même nom que la spec ; demander avant d'écraser un plan existant.
- Ne rien implémenter. Le plan doit être exhaustif et autonome (fichiers et docs cités), car l'implémentation se fera dans une autre discussion.
- Renvoyer à la spec pour les décisions, sans les recopier.

```markdown
# Spec NN — Titre

## Contexte

Objectif en 2-3 lignes. Spec et décisions : `specs/NN_nom.md`.

Cocher chaque case dès que faite et vérifiée.

## Étape 1 — …

- Action concrète.
  - [ ] sous-actions
- [ ] Vérification manuelle par moi (si utile)

## Étape N — Fin

- [ ] Les tests du projet passent (commande dans `CLAUDE.md`).
- [ ] Proposer une mise à jour de `docs/le_theme.md` si besoin (après validation).
```

- Pas d'arrêt entre les étapes, sauf si la spec en demande un (« Je m'arrête et j'attends ta validation. »).
- Finir en donnant le chemin du plan et en rappelant que l'implémentation se fait dans une nouvelle discussion.
