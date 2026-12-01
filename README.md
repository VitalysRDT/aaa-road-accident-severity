# Projet AAA – Gravité des blessures des conducteurs accidentés (France, 2025)

Projet du cours **Analyse de données et Apprentissage Automatique** (IMT Atlantique, enseignant : Bilal Said).

Auteur : Vitalys Rougetet--De Troyane

## Objectif

À partir des fiches BAAC remplies par les forces de l'ordre après chaque accident corporel, prédire si
**le conducteur d'un véhicule impliqué est tué ou blessé hospitalisé plus de 24 h** (indicateur « KSI »,
*killed or seriously injured*), à partir des circonstances de l'accident : conducteur, véhicule, route,
conditions, type de collision.

Il s'agit d'une **classification binaire supervisée** sur des données tabulaires (variables numériques et catégorielles).

## Données

| Source | Contenu | Licence |
|---|---|---|
| [ONISR – Bases de données annuelles des accidents corporels (data.gouv.fr)](https://www.data.gouv.fr/datasets/bases-de-donnees-annuelles-des-accidents-corporels-de-la-circulation-routiere-annees-de-2005-a-2025) | Année 2025 (publiée le 30/10/2026) : caractéristiques, lieux, véhicules, usagers + liste des véhicules immatriculés (âge du véhicule) | Licence Ouverte 2.0 |
| [API Découpage administratif (geo.api.gouv.fr)](https://geo.api.gouv.fr/decoupage-administratif) | Population et surface de chaque commune (pour calculer une densité) | Licence Ouverte 2.0 |

Les fichiers bruts sont versionnés dans `data/` pour que le notebook se charge directement depuis GitHub (aucun téléchargement manuel).
La documentation officielle des variables est dans `docs/`.

## Organisation du dépôt

```
data/raw/        fichiers CSV bruts ONISR 2025 (5 fichiers)
data/external/   population et surface des communes (geo.api.gouv.fr)
docs/            descriptifs officiels des bases (PDF ONISR)
```

## Lancer le projet

- **Google Colab** : ouvrir le notebook depuis GitHub, puis *Exécution > Tout exécuter*.
- **En local** :

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```
