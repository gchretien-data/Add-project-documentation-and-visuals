# Analyse du marché immobilier parisien avec Python

## Contexte

Dans le cadre d'une mission réalisée pour **Les Plus Beaux Logis de Paris**, l'objectif est de développer une solution d'aide à la décision basée sur le Machine Learning.

Deux besoins métier ont été identifiés :

- **Estimer automatiquement la valeur d'un bien immobilier** à partir de ses caractéristiques.
- **Qualifier automatiquement de nouveaux biens** afin de faciliter leur analyse.

---

# Objectifs

- Explorer les données immobilières parisiennes.
- Identifier les tendances du marché.
- Comparer plusieurs modèles de Machine Learning.
- Construire un modèle de prédiction.
- Développer un modèle de classification automatique.
- Formuler des recommandations métier.

---

# Technologies utilisées

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Scikit-learn
- Jupyter Notebook

---

# Analyse exploratoire

Une première phase d'analyse permet de mieux comprendre le marché immobilier parisien avant la phase de modélisation.

Les principaux enseignements sont :

- augmentation du prix moyen au m² entre 2017 et 2020 ;
- prix moyen au m² plus élevé pour les locaux commerciaux ;
- tendances du marché exploitables pour entraîner les modèles de Machine Learning.

---

# Développement des modèles

Le projet repose sur deux approches complémentaires.

## Prédiction de la valeur des biens

Plusieurs modèles de régression sont comparés afin d'identifier la solution la plus performante.

Le modèle retenu est ensuite utilisé pour estimer automatiquement la valeur de nouveaux biens immobiliers.

<p align="center">
<img src="images/prediction_model_comparison.jpg" width="750">
</p>

---

## Qualification automatique des biens

Le modèle **K-Means** permet de regrouper automatiquement les biens présentant des caractéristiques similaires.

Après son entraînement sur les données historiques, il est appliqué à un nouvel échantillon afin de qualifier automatiquement chaque bien.

<p align="center">
<img src="images/automatic_property_classification.jpg" width="750">
</p>

---

# Apports métier

Les deux modèles répondent à des besoins complémentaires :

 Estimer rapidement la valeur d'un bien immobilier.

 Qualifier automatiquement de nouveaux biens.

Ils permettent de :

- accélérer les premières analyses ;
- homogénéiser les estimations ;
- accompagner les équipes dans leurs décisions.

Le Machine Learning constitue une **aide à la décision** et ne remplace pas l'expertise des professionnels de l'immobilier.

---

# Perspectives

Plusieurs pistes d'amélioration peuvent être envisagées :

- intégrer de nouvelles variables (DPE, étage, ascenseur, année de construction...) ;
- tester d'autres algorithmes de Machine Learning ;
- réentraîner régulièrement les modèles avec des données plus récentes.

---

# Contenu du dépôt

```
 Analyse-marche-immobilier-python
│
├── README.md
└── images/
```

---

# Réalisé par

**Géraldine Chrétien**

Projet réalisé dans le cadre de la formation **Business Intelligence Analyst** chez **OpenClassrooms**.
