# Atelier 1 — CI/CD pour le Machine Learning (GitHub Actions + CML)

Projet pédagogique: churn-cml-dvc — Reporting automatique des métriques ML dans GitHub.

## Auteurs
- Otmane TOUHAMI
- Mohamed HAKIM

## Objectif
Mettre en place une CI simple qui:
- Exécute l’entraînement du modèle à chaque `git push`.
- Génère des métriques lisibles dans `metrics.txt` et une image `conf_matrix.png`.
- Publie automatiquement un rapport en commentaire via CML (Continuous Machine Learning).

## Structure du dépôt
```
churn-cml-dvc/
├─ dataset.csv               # Jeu de données tabulaire
├─ script.py                 # Entraînement + prétraitements + métriques + figures
├─ requirements.txt          # Dépendances Python
└─ .github/
   └─ workflows/
      └─ cml-churn.yaml      # Pipeline GitHub Actions + CML
```

## Entraînement local (optionnel)
Prérequis: Python 3.11 recommandé.

```bash
# Créer un environnement virtuel
python -m venv .venv
source .venv/bin/activate  # sous Linux/macOS
# .venv\Scripts\activate  # sous Windows PowerShell

# Installer les dépendances
python -m pip install --upgrade pip
pip install -r requirements.txt

# Lancer l'entraînement
python script.py
```

Sorties attendues (à la racine du repo après exécution):
- `metrics.txt`: résumé F1-score (train/test), etc.
- `conf_matrix.png`: matrice de confusion finale.

## CI/CD avec GitHub Actions + CML
Le workflow `.github/workflows/cml-churn.yaml`:
- Se déclenche sur chaque `push` et sur les Pull Requests.
- Installe Node 16 (pour CML) et Python 3.11.
- Installe les dépendances (`pip install -r requirements.txt`).
- Exécute `python script.py` pour générer `metrics.txt` et `conf_matrix.png`.
- Construit `report.md` et publie automatiquement un commentaire CML contenant:
  - La section "Metrics" (contenu de `metrics.txt`).
  - La section "Confusion Matrix" avec l’image `conf_matrix.png`.

Vous trouverez le commentaire directement sous le commit ou la Pull Request correspondante (onglet Actions/PR).

## Licence
Usage pédagogique pour l’atelier MLOps (GitHub Actions + CML).
