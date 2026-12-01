# Journal des incidents

Chaque incident : constat, commandes utilisées, correction.

---

## Incident n° 1 · Les ex aequo ne sont plus classés par ordre alphabétique (#2)
- **Constat** : Abena et Bella (13 de moyenne) s'affichent dans l'ordre inverse.
- **Analyse** : test écrit hors du dépôt (`../test_ex_aequo.py`), puis recherche automatique du commit fautif :
```bash
  git bisect start HEAD 8288de8
  git bisect run python -m pytest -q ../test_ex_aequo.py
  git bisect reset
```
  Commit fautif : `a311c00e6518a25810746a82a1b29fb731c3db3f` (« refactor: tri plus lisible du classement »).
  Cause : `reverse=True` inversait aussi l'ordre alphabétique des noms.
- **Correction** : tri sur `(-moyenne, nom)` et test de non-régression, PR #26.

## Incident n° 2 · L'affichage Admis/Ajourné a disparu après la fusion de #6 (#30)
- **Constat** : après la fusion de l'option `--tri`, la colonne Admis/Ajourné n'apparaît plus.
- **Analyse** : le conflit prévu entre #5 et #6 a été résolu en gardant une seule des deux versions de la boucle d'affichage.
```bash
  git log --oneline --graph -15
  git log -p -- gestion_notes/__main__.py
```
- **Correction** : PR #31 (`fix(cli): rétablir l'affichage Admis ou Ajourné`).
- **Ce qu'on retient** : après la résolution d'un conflit, relancer `pytest` et le programme avant de pousser.

## Incident n° 3 · develop plante : option --json et statistiques perdues (#7, #8)
- **Constat** : `python -m gestion_notes donnees/exemple.csv` plante avec `AttributeError: 'Namespace' object has no attribute 'json'`, et `pytest` échoue sur `develop`.
- **Analyse** :
```bash
  git log --oneline -- gestion_notes/export.py   # exporter_json n'a jamais été commité
  git show 9962329 --stat                         # le commit --json ne touchait que __main__.py
  git show 8b5dd88 --first-parent -- gestion_notes/__main__.py
  git log -S "exporter_json" --oneline --all      # quand la ligne a été modifiée
```
  1. `export.py` n'avait pas été ajouté (`git add` oublié).
  2. La résolution de conflit `8b5dd88` a supprimé l'import et l'option `--json`.
  3. La PR #33 (statistiques) ne contenait aucun code.
- **Correction** : `fix/7-export-json` et `feature/8-statistiques-promotion`.
- **Ce qu'on retient** : la CI doit être un check **obligatoire** du ruleset ; `git status` avant chaque commit.

## Incident n° 4 · La CI échoue sur toutes les PR (#12)
- **Constat** : onglet Actions, toutes les exécutions de `ci.yml` sont rouges, sans qu'aucun test ne tourne.
- **Analyse** : `ci.yml` et `dependabot.yml` commençaient par la ligne ```` ```yaml ```` copiée depuis un document Markdown : le YAML était invalide.
```bash
  head -3 .github/workflows/ci.yml
```
- **Correction** : PR `fix/12-ci-yaml`, puis le check `ci` rendu obligatoire dans le ruleset `protection-main-develop`.

## Incident n° 5 · Bug en production v1.0.0 : CSV enregistré par Excel (v1.0.1)
- **Constat** : avec un fichier CSV enregistré par Excel, le premier nom est précédé d'un caractère invisible (BOM, `﻿`).
- **Analyse** : test de reproduction `test_lecture_fichier_excel_avec_bom`.
- **Correction** : branche `hotfix/1.0.1` créée depuis `main`, lecture en `utf-8-sig`, version 1.0.1, tag `v1.0.1`, puis report dans `develop` (PR `hotfix/1.0.1 → develop`).
```bash
  git switch -c hotfix/1.0.1 main
  git tag -a v1.0.1 -m "Version 1.0.1"
  git push origin v1.0.1
```

## Incident n° 6 · Version 1.0.0 fusionnée trop tôt dans develop (PR #44)
- **Constat** : la PR `release/1.0.0 → develop` (#44) a été fusionnée **avant** la PR vers `main`.
- **Analyse** : on ne réécrit jamais une branche partagée (`develop` est protégée, pas de `push --force`). On annule donc avec un **nouveau commit** inverse.
```bash
  git revert 1ca6461      # équivalent du bouton « Revert » de GitHub
```
  Bouton **Revert** sur la PR #44 → PR #46 (`Revert "chore(release): version 1.0.0"`).
- **Conséquence** : `develop` est resté en 0.9.0. Corrigé lors du report du correctif 1.0.1 : conflit de version résolu en gardant `1.0.1`.
- **Ce qu'on retient** : fusionner d'abord vers `main`, poser le tag, **puis** reporter dans `develop`.
