# Projet AAA – Gravité des blessures des conducteurs accidentés (France, 2025)

Projet du cours **Analyse de données et Apprentissage Automatique** (IMT Atlantique, enseignant : Bilal Said).

Auteur : Vitalys Rougetet--De Troyane

| Notebook | Contenu | Colab |
|---|---|---|
| `AAA_Projet_Gravite_Accidents_2025.ipynb` | notebook principal : données, EDA, exploration non supervisée, modèles de base et d'ensemble (nested CV), modèles améliorés et tuning | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VitalysRDT/aaa-road-accident-severity/blob/main/AAA_Projet_Gravite_Accidents_2025.ipynb) |
| `AAA_Projet_Ce_Qui_N_A_Pas_Marche.ipynb` | essais abandonnés et pièges évités (ce qui n'a pas marché) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VitalysRDT/aaa-road-accident-severity/blob/main/AAA_Projet_Ce_Qui_N_A_Pas_Marche.ipynb) |

## Objectif

À partir des fiches BAAC remplies par les forces de l'ordre après chaque accident corporel, prédire si
**le conducteur d'un véhicule impliqué est tué ou blessé hospitalisé plus de 24 h** (indicateur « KSI »,
*killed or seriously injured*), à partir des circonstances de l'accident : conducteur, véhicule, route,
conditions, type de collision.

Il s'agit d'une **classification binaire supervisée** sur des données tabulaires (variables numériques et catégorielles), avec environ 18 % de cas positifs.

## Résultats principaux

Jeu de test : 17 190 conducteurs (20 %, séparation groupée par accident), jamais utilisé pour les choix.

| Modèle | AP test | ROC AUC test |
|---|---|---|
| **LightGBM optimisé avec Optuna (modèle final)** | **0,6668** (IC 95 % : 0,649 – 0,686) | 0,8991 |
| LightGBM (partie 5), stacking optimisé, XGBoost | 0,6664 – 0,6674 | 0,8994 – 0,8995 |
| Réseau de neurones (MLP PyTorch) | 0,6573 | 0,8956 |
| Régression logistique polynomiale (degré 2) | 0,6406 | 0,8896 |
| Régression logistique | 0,6293 | 0,8860 |
| Dummy (hasard) | 0,1758 | 0,5000 |

- Les modèles de **gradient boosting** sont à égalité (bootstrap apparié par accident) : on garde un modèle simple, un LightGBM seul plutôt que le stacking (règle « à une erreur-type près »). Ils battent nettement le MLP et les régressions logistiques, surtout grâce aux **interactions** entre variables.
- Le **feature engineering** compte bien plus que le choix du modèle : −0,055 d'AP sans les variables construites (écart de masse, densité de la commune…).
- Avec un seuil « secours », le modèle détecte **79,5 % des cas graves** en alertant pour 28,5 % des conducteurs.
- Limites : la base ne contient que des accidents avec au moins une victime (biais de sélection), l'indicateur « blessé hospitalisé » n'est plus labellisé depuis 2019, et une seule année est étudiée.

## Données

| Source | Contenu | Licence |
|---|---|---|
| [ONISR – Bases de données annuelles des accidents corporels (data.gouv.fr)](https://www.data.gouv.fr/datasets/bases-de-donnees-annuelles-des-accidents-corporels-de-la-circulation-routiere-annees-de-2005-a-2025) | Année 2025 (publiée le 30/10/2026) : caractéristiques, lieux, véhicules, usagers + liste des véhicules immatriculés (âge du véhicule) | Licence Ouverte 2.0 |
| [API Découpage administratif (geo.api.gouv.fr)](https://geo.api.gouv.fr/decoupage-administratif) | Population et surface de chaque commune (pour calculer une densité) | Licence Ouverte 2.0 |

Les fichiers sont versionnés dans `data/` : le notebook les lit en local si le dépôt est cloné, sinon directement depuis GitHub (Colab). Il n'y a aucun téléchargement manuel.
La documentation officielle des variables est dans `docs/`.

## Organisation du dépôt

```
AAA_Projet_Gravite_Accidents_2025.ipynb   notebook principal
AAA_Projet_Ce_Qui_N_A_Pas_Marche.ipynb    notebook des essais qui n'ont pas marché
data/raw/          fichiers CSV bruts ONISR 2025 (5 fichiers)
data/external/     population et surface des communes (geo.api.gouv.fr)
data/processed/    jeux train/test préparés (produits par le notebook principal)
results/           résultats des calculs longs (nested CV, Optuna…), relus si RECOMPUTE = False
docs/              descriptifs officiels des bases (PDF ONISR)
```

## Lancer le projet

- **Google Colab** : cliquer sur le badge ci-dessus, puis *Exécution > Tout exécuter*. Les calculs longs (nested CV, Optuna) sont relus depuis `results/` ; mettre `RECOMPUTE = True` pour tout recalculer (≈ 1 h 30 sur 12 cœurs, beaucoup plus sur Colab).
- **En local** :

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Sur macOS, XGBoost et LightGBM ont besoin d'OpenMP : `brew install libomp`.
