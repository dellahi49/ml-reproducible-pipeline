# Pipeline ML reproductible : Breast Cancer Wisconsin

Pipeline de classification binaire (régression logistique + normalisation)
orchestré avec DVC.

## Structure
- `src/` : prepare.py, train.py, evaluate.py
- `params.yaml` : paramètres de l'expérience
- `dvc.yaml` : définition du pipeline
- `data/processed/`, `models/`, `reports/` : sorties générées

## Installation
```bash
python -m venv .venv
source .venv/bin/activate   # Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

## Exécution
```bash
dvc repro
dvc dag
dvc metrics show
```

## Modifier une expérience
Changer une valeur dans `params.yaml` (ex. `train.C`) puis relancer `dvc repro` :
seules les étapes impactées sont réexécutées.

## Résultats
Les métriques (accuracy, precision, recall, F1) sont dans `reports/metrics.json`.