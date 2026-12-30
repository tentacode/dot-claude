---
description: Créer un ou plusieurs fichiers de code en prenant exemple sur une architecture existante.
disable-model-invocation: true
---

# Créer du code à partir d'un code existant

Tu suivras les directions de CLAUDE.md à moins que ce skill les contredise, dans ce cas ce skill est prioritaire.

On appellera "code source" le code dont on s'inspire pour créer le nouveau code, qu'on appellera "code dupliqué".

## Prompt et fonctionnement

L'appel au skill doit impérativement être accompagné d'un prompt valide. S'il manque une information nécessaire à la compréhension du skill, tu l'indiqueras ou si tu es capable de deviner l'information manquante tu proposeras avec `AskUserQuestion`.

Le prompt doit indiquer :

- Le code ou le répertoire cible du code source.
- Des instructions sur ce qui change dans le code source.
- Une indication sur où doit exister le code dupliqué, peut être deviné avec les instructions.
- Si nécessaire (non obligatoire) des indications supplémentaires qui aideront la génération du code. (par exemple : "on utilisera le service d'OCR, qui n'est pas dans le code source")

Le prompt est invalide si on demande de copier des éléments qui n'ont pas de sens (ça peut être une erreur), dans ce cas on pourra demander des précisions.

Tu copieras les fichiers en modifiant leurs noms quand c'est nécessaire.

### Exemple de prompt :

J'ai une feature : `src/features/DogFeeder` qui comporte un controller, une vue, un modèle ORM pour une table dog_feeder, il utilise un service de log en fichier.

Je veux créer une feature : `src/features/CatFeeder`. Le prompt peut ressembler à :

```
/make-smart en copiant la feature DogFeeder je veux créer une feature CatFeeder, les logs seront gérés en mémoire on ne veut pas stocker de fichier. Quand un CatFeeder est vendu on veut envoyer un message sur Slack.
```

### Run du prompt

Ici tu détectes tout seul que le dossier dont s'inspirer est src/features/DogFeeder et que tout ce qui est nommé "Dog" devra être nommé "Cat" (CatFeederController, CatFeederEntity, CatFeederUseCase, etc.).

Tu devineras tout seul le nom de la table "cat_feeder", et les autres éléments.

Tu utiliseras le service Slack existant, en proposant un message pour la notification Slack.

Mais tu avertiras qu'on n'a pas de log en mémoire pour l'instant, tu demanderas s'il faut mettre un placeholder et prévoir l'implémentation plus tard ou si tu veux que ça fasse partie de la tâche.

Si une information est impossible à deviner, par exemple getRaces, tu proposeras de mettre un placeholder (`["Siamois"]`) ou qu'on fournisse une ou plusieurs valeurs.

Si une classe est spécifique, par exemple utilise une interface mais a des champs libres (un DTO qui est différent entre chaque feature par exemple), tu proposeras une implémentation minimum avec un placeholder, ou tu feras une boucle pour ajouter les champs spécifiques.

## Spécifiques

Pour chaque partie du code spécifique (ex : une enum dans une classe, un service spécifique à injecter en dépendance), poser la question avec `AskUserQuestion` pour proposer :

- De mettre un "placeholder", si possible le placeholder doit être fonctionnel. Exemple : une enum avec une seule valeur, un champ string, si possible en fonction du contexte (John Doe, Chat Siamois, Maison individuelle). Seulement si le placeholder est pertinent.
- D'ajouter des champs/services/code spécifiques, voir ci-dessous.

Exception : si la valeur spécifique peut être déduite, on utilisera celle-ci (ex: getSlug() { return 'cat-feeder'; }), on ne pose pas de questions.

S'il s'agit de plusieurs champs complexes (par exemple des noms de colonnes dans une entité qui sont différents entre le code source et le code dupliqué), on proposera une "boucle" de création avec `AskUserQuestion`, ex:

- Veux-tu ajouter un nouveau champ dans l'entité "Cat" Oui / Non
- Selon le type de données demandé :
  - Propositions de différents choix directement avec `AskUserQuestion`
  - Saisie ouverte précédée d'un message par exemple "Quel est le nom et le type de la donnée que tu veux ajouter" -> vérification de la cohérence
- Veux-tu ajouter un nouveau champ ?

## Fichiers externes

Ne pas oublier qu'il peut y avoir des fichiers hors du dossier copié qu'il faut quand même modifier, par exemple :

- Ajouter une migration.
- Modifier de la documentation.
- Ajouter une route pour un nouveau controller.
- Ajouter une requête dans Bruno.
- Modifier le frontend pour prendre en compte le nouveau service.
- Ajouter / modifier un test.

## Avant génération

Lister les fichiers à créer et à modifier (fichiers externes compris), puis attendre ma validation.

## Après génération

Exécuter les tests, le lint et la vérification des types pour vérifier qu'il n'y a pas de régression.