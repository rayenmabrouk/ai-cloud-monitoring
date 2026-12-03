# AI Cloud Monitoring — prédiction de la charge CPU (MLOps)

Projet académique (EPI Digital School, 2026). Un modèle de machine learning prédit le CPU moyen d'une machine **5 minutes à l'avance** à partir des métriques collectées par Prometheus. Le cycle de vie du modèle (entraînement, comparaison, registre, déploiement, supervision) est automatisé avec MLflow, Docker et Jenkins.

## Architecture

```
stress-ng ──► Node Exporter ──► Prometheus ──► features (mlops/src/features.py)
                                                   │
                       entraînement ◄──────────────┴──────────────► API FastAPI (/predict-live)
                       (scikit-learn)                                     │
                            │                                             ▼
                       MLflow (essais + registre)                  /metrics ──► Prometheus
                            │
                      alias « production » ──► image Docker ──► déploiement avec rollback (Jenkins)
```

## Données et modèle

- **Charge générée** avec `stress-ng` (`mlops/load/generate_load.sh`) par paliers (repos, 25 %, 55 %, 85 %, 100 %), répétés sur plusieurs cycles ; les phases sont décrites dans `mlops/reference/load_phases.csv`.
- **Collecte** : un point toutes les 15 secondes via Prometheus et Node Exporter (`deploy/prometheus.yml`).
- **Cible** : CPU moyen 5 minutes plus tard (`HORIZON_STEPS = 20` × 15 s).
- **Variables** : CPU courant, variation sur 1 minute, variation sur 5 minutes.
- **Modèles comparés** : `RandomForestRegressor` et `LinearRegression` (scikit-learn).
- **Évaluation honnête** : un cycle entier est gardé pour le test et jamais vu à l'entraînement ; un second jeu (`mlops/reference/holdout`) sert de deuxième test.
- **Référence** : la *persistance* (« le CPU dans 5 minutes sera celui d'aujourd'hui »). Le score est la MAE, en points de CPU.

## MLflow

Chaque essai est enregistré dans MLflow (paramètres, MAE, MAE de la persistance, amélioration en %, modèle). Avec `--register`, le meilleur modèle est inscrit dans le registre sous le nom `cpu-forecaster` et reçoit l'alias `production` **uniquement s'il bat la persistance**.

```bash
# essai sans toucher au registre
python mlops/src/train_reference.py --test-cycle 3 --experiment AI-Cloud-Monitoring-essais

# entraînement officiel : enregistre le modèle s'il bat la persistance
python mlops/src/train_reference.py --register
```

Le serveur MLflow tourne comme service systemd (`deploy/mlflow.service`, port 5000).

## API

FastAPI (`api/main.py`), conteneurisée avec le `Dockerfile` :

| Route | Rôle |
|---|---|
| `GET /health` | état de l'API |
| `POST /predict` | prédiction à partir des variables fournies |
| `GET /predict-live` | prédiction à partir des métriques lues en direct dans Prometheus |
| `GET /metrics` | métriques Prometheus : CPU prédit, CPU courant, variations, version du modèle en service |

## Pipeline Jenkins

`Jenkinsfile` : préparation de Python → tests → vérification de la supervision → entraînement → registre MLflow → build de l'image Docker → déploiement de l'API **avec rollback** → test de fumée (`/predict-live`) → vérification de la supervision.

## Déploiement

Réalisé sur une instance AWS EC2 (Ubuntu) : Docker, Prometheus, Node Exporter, stress-ng et MLflow.

```bash
pip install -r requirements.txt -r requirements-mlops.txt
```
