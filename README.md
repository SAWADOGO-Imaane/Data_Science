# 🏦 Projet Data Science : Classification et Clustering sur les Clients Bancaires

## 📋 Description du Projet

Ce projet est une étude complète de **data science** portant sur le **marketing bancaire**. L'objectif principal est de prédire si un client va souscrire à un produit bancaire (dépôt à terme) en fonction de caractéristiques personnelles, comportementales et de données sur les campagnes marketing.

### Objectifs
- 📊 **Exploration et analyse** des données des clients bancaires
- 🎯 **Classification** : Prédire la souscription (oui/non)
- 🔍 **Clustering** : Segmenter les clients en groupes homogènes
- 📈 **Insights** : Identifier les facteurs influençant la décision de souscription

---

## 📁 Structure du Projet

```
Projet Mme KIEMDE/
├── Bank_full.ipynb                 # Notebook principal d'analyse
├── bank+marketing/
│   └── bank/
│       └── bank-full.csv           # Dataset complet des clients bancaires
└── README.md                        # Ce fichier
```

---

## 📊 Dataset

### Source
**Bank Marketing Dataset** - UCI Machine Learning Repository

### Caractéristiques
- **Nombre d'enregistrements** : 45,211 clients
- **Nombre de variables** : Données démographiques, professionnelles, financières et de campagne marketing
- **Format** : CSV (délimiteur : `;`)

### Variables Principales
| Catégorie | Variables | Description |
|-----------|-----------|-------------|
| **Démographiques** | age, job, marital, education, default, housing, loan | Infos personnelles et statut financier |
| **Campagne** | campaign, pdays, previous, poutcome | Historique des campagnes marketing |
| **Économiques** | emp.var.rate, cons.price.idx, cons.conf.idx, euribor3m, nr.employed | Indicateurs économiques |
| **Cible** | y | Souscription (yes/no) |

---

## 🔧 Technologies et Bibliothèques

- **Python** 3.8+
- **Pandas** : Manipulation et analyse des données
- **NumPy** : Calculs numériques
- **Scikit-learn** : Machine Learning (prétraitement, modèles)
- **Matplotlib** : Visualisation statique
- **Seaborn** : Visualisation statistique avancée
- **Jupyter Notebook** : Environnement interactif

### Installation

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

---

## 🚀 Utilisation

### Prérequis
1. Python 3.8 ou supérieur
2. Les bibliothèques listées ci-dessus

### Exécution

1. **Cloner le dépôt**
   ```bash
   git clone https://github.com/SAWADOGO-Imaane/Data_Science.git
   cd "Projet Mme KIEMDE"
   ```

2. **Lancer Jupyter Notebook**
   ```bash
   jupyter notebook Bank_full.ipynb
   ```

3. **Exécuter les cellules** dans l'ordre pour reproduire l'analyse

---

## 📊 Contenu du Notebook

### 1️⃣ Exploration des Données
- Chargement et aperçu du dataset
- Identification des variables (numériques vs catégorielles)
- Détection des valeurs manquantes
- Statistiques descriptives

### 2️⃣ Analyse Descriptive
- Distribution de la variable cible (souscription)
- Analyse univariée et multivariée
- Visualisations : histogrammes, boxplots, heatmaps

### 3️⃣ Prétraitement des Données
- Encodage des variables catégorielles
- Normalisation/Standardisation des variables numériques
- Gestion des valeurs aberrantes
- Traitement des déséquilibres de classe

### 4️⃣ Modélisation (Classification)
Modèles testés :
- Régression Logistique
- Arbres de Décision
- Forêts Aléatoires
- SVM
- Gradient Boosting

### 5️⃣ Clustering
- K-Means
- Hiérarchique
- Analyse des clusters

### 6️⃣ Résultats et Interprétation
- Métriques de performance (Accuracy, Precision, Recall, F1-Score, AUC-ROC)
- Matrice de confusion
- Importance des variables
- Recommandations

---

## 📈 Résultats Clés

Les résultats détaillés et visualisations se trouvent dans le notebook. Les principaux insights incluent :
- Identification des clients les plus susceptibles de souscrire
- Facteurs de conversion importants
- Segments de clients avec comportements distincts
- Recommandations pour optimiser les campagnes marketing

---

## 👥 Auteur

**SAWADOGO Imaane**

---

## 📄 Licence

Ce projet est fourni à titre éducatif.

---

## 🔗 Ressources Utiles

- [UCI Machine Learning Repository - Bank Marketing Dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Pandas Documentation](https://pandas.pydata.org/)

---

## 📝 Notes

- Le dataset contient un **déséquilibre de classe** important (majorité de "non")
- Les variables économiques ont un impact notable sur le taux de souscription
- L'optimisation des seuils de classification peut améliorer les performances selon l'objectif métier

---

**Dernière mise à jour** : Avril 2026
