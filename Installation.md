# Installation

## Récupérer le projet
```bash
git clone https://github.com/equipe-gestion-notes/gestion-notes.git
cd gestion-notes
```

## Environnement Python
| Système | Créer | Activer |
|---|---|---|
| Windows (PowerShell) | `python -m venv .venv` | `.venv\Scripts\activate` |
| Linux / macOS | `python3 -m venv .venv` | `source .venv/bin/activate` |

Puis : `pip install -e ".[dev]"`

## Hooks de l'équipe (obligatoire pour contribuer)
```bash
git config core.hooksPath .githooks
```
Vérification : `git commit --allow-empty -m "test"` doit être **refusé**.

## Vérifier que tout marche
```bash
pytest
ruff check .
python -m gestion_notes donnees/exemple.csv
```
