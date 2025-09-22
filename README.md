
### Projet de prédiction de défaut de paiement d'un prêt

#### Un projet d'analyse exploratoire des données et de modélisation prédictive

-----

### 🚀 Vue d'ensemble du projet

Ce projet a pour objectif de développer un modèle de Machine Learning pour prédire si un emprunteur est susceptible de ne pas rembourser son prêt. L'analyse se base sur un jeu de données réel qui présente des défis courants en science des données, notamment un déséquilibre des classes, des valeurs manquantes et de la multicolinéarité. Le but final est de fournir un outil fiable pour aider les institutions financières à atténuer les risques de crédit.

-----

### 📁 Structure du projet

  * **`notebooks/`** : Ce dossier contient les notebooks Jupyter.
      * `loan_default_cleaning_preparing.ipynb` : Notebook de nettoyage et préparation des données. 
      * `loan_default_model.ipynb` : Notebook pour la création, l'entraînement et l'évaluation du modèle de classification Gradient Boosting.
  * **`requirements.txt`** : Liste des bibliothèques Python nécessaires pour exécuter les notebooks.
  * **`.gitignore`** : Fichier pour ignorer les données et les fichiers de cache.
  * **`README.md`** : Ce fichier de description.

-----

### ⚙️ Prérequis

Pour exécuter ce projet localement, assurez-vous que les bibliothèques indiquées dans `requirements.txt` sont installées. La méthode la plus simple est d'utiliser `pip` avec le fichier `requirements.txt` inclus.

```bash
pip install -r requirements.txt
```

-----

### 💾 Données

Le jeu de données utilisé dans ce projet provient de la plateforme Kaggle [Loan Default Dataset](https://www.kaggle.com/datasets/yasserh/loan-default-dataset/data).

Veuillez télécharger le fichier suivant depuis la page de la compétition et le placer dans un dossier `data/` à la racine de ce projet :

  * `Loan_Default.csv`

**Note** : Le dossier `data/` et son contenu sont ignorés par Git via le fichier `.gitignore` afin de garder le dépôt léger et propre.

-----

### 📈 Analyse et Résultats

Le workflow d'analyse est divisé en deux parties, reflétées par la structure des notebooks :

1.  **Préparation des données** (`loan_default_cleaning_preparing.ipynb`) :

      * Gestion des valeurs manquantes.
      * Suppression des valeurs aberrantes.
      * Encodage des variables catégorielles.
      * Equilibrage des labels avec un sur-échantillonnage **SMOTE**. 

3.  **Création, entrainement et prédiction du modèle** (`loan_default_model.ipynb`) :

      * Utilisation du `Gradient Boosting` avec une recherche des meilleurs paramètres à l'aide d'un `GridSearchCV` (partie commentée dans le notebook).
      * Création d'un modèle final avec les paramètres optimaux issus du Grid Search.
      * Évaluation du modèle avec un `Classification report` et une `Matrice de confusion` : une précision globale de **91%**, avec un rappel de **98%** et un F1-score de **91%** pour la classe d'intérêt (prêt non remboursé), démontrant une bonne capacité à identifier les cas de défaut.

Les visualisations, les commentaires et les résultats détaillés de l'analyse peuvent être consultés directement dans les notebooks.

-----

### ✒️ Auteur

**Bilal BEN HAROUAL** - [Profil GitHub](https://github.com/BilBenHar)
