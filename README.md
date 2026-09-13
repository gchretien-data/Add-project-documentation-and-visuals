# 🏠 Analyse du marché immobilier parisien avec Python

## 📌 Contexte

Dans le cadre de ma formation **Business Intelligence Analyst chez OpenClassrooms**, ce projet avait pour objectif de développer une solution d'aide à la décision pour **Les Plus Beaux Logis de Paris**, à partir de données immobilières historiques.

Deux besoins métier ont été identifiés :

- **estimer automatiquement la valeur d'un bien immobilier** à partir de ses caractéristiques ;
- **qualifier automatiquement de nouveaux biens** afin de faciliter l'analyse des opportunités.

Le projet s'appuie sur l'analyse de plus de **26 000 transactions immobilières parisiennes entre 2017 et 2021**.

---

## 🎯 Objectifs

- Explorer et préparer les données immobilières.
- Identifier les principales tendances du marché parisien.
- Comparer plusieurs modèles de Machine Learning.
- Sélectionner un modèle de prédiction adapté.
- Utiliser une méthode de clustering pour qualifier automatiquement des biens.
- Interpréter les résultats dans une logique d'aide à la décision.

---

## 🛠️ Outils et technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- SciPy
- Scikit-learn

---

## 🔎 Analyse exploratoire

Une première phase d'analyse a permis d'étudier l'évolution du marché immobilier parisien et de préparer les données nécessaires à la modélisation.

L'analyse met notamment en évidence l'évolution du **prix moyen au m² des appartements entre 2017 et 2021**.

![Évolution du prix moyen au m²](images/evolution-prix-m2.png)

Cette étape permet de replacer les résultats des modèles dans leur contexte métier avant de passer à la prédiction.

---

## 🤖 Prédiction de la valeur des biens

Plusieurs algorithmes de régression ont été comparés afin d'identifier la solution la plus performante :

- Régression linéaire ;
- Arbre de décision ;
- Random Forest ;
- Gradient Boosting.

### Comparaison des modèles

![Comparaison des modèles de prédiction](images/prediction_model_comparison.jpg)

Le **Random Forest** a été retenu comme modèle final en raison de ses performances sur les données de test.

Sur l'ensemble des biens, il obtient une **MAPE d'environ 3,22 %**.

Sur le périmètre spécifique des appartements, les travaux complémentaires ont permis d'obtenir une **MAPE d'environ 3,02 %**.

Le modèle peut ensuite être appliqué à de nouveaux biens afin de fournir une première estimation de leur valeur.

---

## 🧩 Qualification automatique des biens avec K-Means

Une deuxième approche a été développée afin de **qualifier automatiquement les biens immobiliers**.

Le modèle **K-Means** permet d'identifier des groupes de biens présentant des caractéristiques similaires à partir des données historiques.

### Clustering sur les données historiques

![Clustering K-Means](images/kmeans-clustering.png)

L'analyse fait apparaître **deux clusters**, construits notamment à partir de la surface réelle et du prix au m².

Cette segmentation constitue une méthode complémentaire à la prédiction : elle permet de positionner un bien par rapport aux caractéristiques observées dans l'historique.

---

## 🏘️ Application à de nouveaux biens

Le modèle de clustering a ensuite été appliqué à un portefeuille de **40 nouveaux biens**.

### Qualification automatique du portefeuille

![Qualification automatique des nouveaux biens](images/automatic_property_classification.jpg)

Chaque nouveau bien peut ainsi être rattaché automatiquement à l'un des groupes identifiés à partir des données historiques.

Cette qualification fournit une première lecture du portefeuille et permet d'accélérer l'analyse des nouvelles opportunités.

---

## 💡 Apports métier

Les deux approches répondent à des besoins complémentaires.

### Random Forest

- Fournir une première estimation de la valeur d'un bien.
- Homogénéiser les estimations.
- Accélérer l'évaluation des opportunités.

### K-Means

- Qualifier automatiquement de nouveaux biens.
- Identifier des groupes présentant des caractéristiques similaires.
- Faciliter la priorisation et l'analyse des dossiers.

Ces modèles constituent des **outils d'aide à la décision**. Ils ne remplacent pas l'expertise métier nécessaire à la validation finale d'une opportunité immobilière.

---

## 🧠 Compétences développées

### Data Analysis

- Préparation et nettoyage des données
- Analyse exploratoire
- Analyse statistique
- Data Visualisation
- Interprétation des résultats

### Machine Learning

- Préparation des données pour la modélisation
- Séparation des données d'entraînement et de test
- Comparaison de plusieurs modèles prédictifs
- Évaluation des performances
- Random Forest
- Clustering K-Means
- Application des modèles à de nouvelles données

### Business Intelligence & aide à la décision

- Traduction d'un besoin métier en problématique analytique
- Sélection d'indicateurs de performance
- Comparaison de solutions à partir de résultats mesurables
- Interprétation métier des modèles
- Formulation de recommandations
- Communication des limites d'une analyse

---

## 🔄 Limites et perspectives

Plusieurs pistes permettraient de poursuivre l'amélioration de la solution :

- enrichir les données avec de nouvelles caractéristiques des biens ;
- intégrer des variables métier complémentaires ;
- tester d'autres algorithmes ;
- actualiser régulièrement les données ;
- réentraîner les modèles afin de tenir compte de l'évolution du marché.

La performance d'un modèle reste dépendante de la **qualité, de la représentativité et de l'actualisation des données disponibles**.

---

## 👤 Réalisé par

**Géraldine Chrétien**

Projet réalisé dans le cadre de la formation **Business Intelligence Analyst** chez **OpenClassrooms**.
