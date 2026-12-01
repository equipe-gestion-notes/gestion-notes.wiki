# Conventions de l'équipe

## Branches (GitFlow)
- `main` : versions publiées, protégée.
- `develop` : intégration, protégée.
- `feature/<numéro>-<sujet>` ou `fix/<numéro>-<sujet>` : une par issue, créée depuis `develop`.
- `release/<version>` : préparation d'une version, depuis `develop`.
- `hotfix/<version>` : correctif en production, depuis `main`, puis reporté dans `develop`.

## Messages de commit
Format Conventional Commits : `type(portée): description`.
Types : feat, fix, docs, style, refactor, test, chore, ci, build, perf, revert.
Un commit = une modification logique. Le hook `commit-msg` et la CI vérifient le format.

## Pull requests
1. Vers `develop` (ou `main` pour `release/` et `hotfix/`), avec `Closes #numéro`.
2. Branche nettoyée avec `git rebase -i develop` avant la revue.
3. CI verte obligatoire (tests, ruff, messages de commit).
4. Fusion par « Create a merge commit » (jamais de squash).
5. Code écrit avec une IA : signalé dans la description.

## Qui relit qui
Yanava → Yasmine · Soureya → Yanava · Morokov → Soureya · Esso → Morokov · Yasmine → Esso

## Interdits
Pas de commit direct sur `main` ou `develop`, pas de `push --force` sur une branche partagée, pas de `--no-verify`, aucun secret dans le dépôt.
