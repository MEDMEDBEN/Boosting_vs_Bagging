<<<<<<< HEAD
# Projet Codetecp – Comparaison Bagging vs Boosting

Ce dépôt contient un notebook qui met en place une **comparaison avancée de modèles d’ensemble** (Bagging vs Boosting) sur **trois jeux de données** : Titanic, Adult Income et Credit Card Fraud. Le travail couvre **la préparation des données**, **l’optimisation d’hyperparamètres**, **l’évaluation multi‑métriques** et **des visualisations de performance**.

## Contenu du dépôt

- **Codetecp.ipynb** : notebook principal contenant tout le pipeline.
- **creditcard.csv** : dataset local pour la fraude à la carte bancaire (utilisé si présent).

## Objectif

Comparer :
- **Bagging** : Random Forest
- **Boosting** : XGBoost et LightGBM (avec GOSS)

Avec un focus sur :
- les métriques de performance (Accuracy, Precision, Recall, F1‑Score, ROC‑AUC)
- le **temps d’entraînement**
- les **courbes ROC**, **matrices de confusion** et **importances des features**

## Ce qui a été réalisé dans le notebook

### 1) Bloc 1 – Importations & Fonctions utilitaires

- Import des librairies : `pandas`, `numpy`, `matplotlib`, `seaborn`, `sklearn`, `xgboost`, `lightgbm`.
- Configuration des graphiques.
- Fonctions d’évaluation :
  - `evaluate_model()` (Accuracy, Precision, Recall, F1‑Score, ROC‑AUC)
  - `plot_confusion_matrix()`
  - `plot_feature_importance()`
  - `plot_roc_curve()`
  - `compare_models_visualization()` (barres groupées + heatmap)
- Initialisation des structures de stockage : `all_results`, `training_times`.

### 2) Bloc 2 – Dataset Titanic (classification binaire)

- Chargement du dataset Titanic depuis une URL publique.
- Préparation :
  - sélection de features (`Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`, `Embarked`)
  - imputation des valeurs manquantes
  - encodage catégoriel
  - création de nouvelles features (`FamilySize`, `IsAlone`)
- Split train/test.
- Entraînement et évaluation de 3 modèles :
  - Random Forest (GridSearchCV)
  - XGBoost (RandomizedSearchCV)
  - LightGBM (GOSS)
- Visualisations : matrice de confusion, importance des features, courbe ROC.
- Comparaison des résultats sur Titanic.

### 3) Bloc 3A – Dataset Adult Income (classification binaire)

- Chargement depuis l’archive UCI.
- Nettoyage : suppression des NA.
- Encodage de la cible `income` (>50K).
- Encodage des variables catégorielles avec `LabelEncoder`.
- Split train/test.
- Entraînement et évaluation :
  - Random Forest (GridSearchCV)
  - XGBoost (RandomizedSearchCV)
  - LightGBM (GOSS)
- Visualisations et comparaison des modèles.

### 4) Bloc 3B – Dataset Credit Card Fraud (classification déséquilibrée)

- Chargement depuis une URL publique (fallback sur données synthétiques si indisponible).
- Sous‑échantillonnage pour accélérer l’entraînement.
- Standardisation de `Amount`.
- Split train/test avec stratification.
- Entraînement et évaluation :
  - Random Forest (`class_weight='balanced'`)
  - XGBoost (`scale_pos_weight`)
  - LightGBM (`is_unbalance=True`, GOSS)
- Visualisations : matrice de confusion, importance des features.
- Comparaison des résultats sur Credit Fraud.

## Métriques utilisées

- **Accuracy**
- **Precision**
- **Recall**
- **F1‑Score**
- **ROC‑AUC** (binaire ou multi‑classe selon le dataset)

## Visualisations produites

- Matrices de confusion (Heatmap)
- Courbes ROC
- Importance des features (Top‑N)
- Comparaison multi‑métriques (barres groupées + heatmap)

## Remarques

- Le dataset Credit Card Fraud est fortement déséquilibré (~0.17% de fraudes). Les modèles intègrent des mécanismes de gestion du déséquilibre.
- Des jeux de données synthétiques sont utilisés si un dataset réel est indisponible.

## Comment exécuter

1. Ouvrir **Codetecp.ipynb** dans VS Code ou Jupyter.
2. Exécuter les cellules dans l’ordre.
3. Vérifier que `creditcard.csv` est bien présent si vous souhaitez utiliser le fichier local.

---

Auteur : travail réalisé dans le notebook Codetecp.ipynb
=======
# Boosting_vs_Bagging
Comparer Boosting et Bagging  
>>>>>>> cb2604873e4a2340c1b9307fdfb5e63de859060c
