# Stratégie d'aversion au risque sur les actions américaines : AE-MLP, Random Forest et XGBoost


---

# 1. Project Information

Fill in the following information.

- **Project Title:** Stratégie d'aversion au risques hebdomadaire sur le marché des actions américaines: AE-MLP, Random Forest et XGBoost.
- **Group Name:** 7
- **Group Members:**  
  - Student 1 – Chaher Abdelmoumen
  - Student 2 – Albert Davit 
  - Student 3 – Heloise David-Duplouich
  - Student 4 - Françoit Mo
  - Student 5 - Elora Munoz

- **Course Name:** Machine Learning
- **Instructor:** Nicolas De Roux & Mohamed EL FAKIR
- **Submission Date:** 06/12/2026

---

# 2. Project Description

📌 **Instructions:**  
Write a short paragraph explaining the **problem addressed by the project**.

Include:

- The context of the problem
- Why the problem is interesting or important
- Who might benefit from solving it

✏️ **Write your description below:**

Ce projet vise à suivre chaque semaine le marché actions américaines tout en limitant les risques. Trois modèles de machine learning estiment la probabilité d'une hausse du marché la semaine suivante. Selon leurs prévisions, le niveau d’investissement est ajusté entre 0 et 100 %.

L’objectif est de rester investi lorsque le marché est favorable et de réduire son exposition lorsque les risques augmentent. Le projet cherche aussi à savoir si les indicateurs de volatilité, d’asymétrie et de stress financier peuvent améliorer les décisions d’investissement et limiter les pertes en période de crise.

Cette stratégie s’adresse aux gérants et aux investisseurs qui souhaitent suivre le marché tout en protégeant leur capital.

Le but n'est pas de faire mieux que le marché, mais de limiter les pertes.

---

# 3. Project Goal

📌 **Instructions:**  
Clearly explain **what the project aims to achieve**.

Your answer should describe:

- What the system predicts, classifies, or analyzes
- What a successful solution looks like

Example goals:

- Predict housing prices from property features
- Classify medical images into disease categories
- Detect sentiment in text reviews
- Forecast electricity consumption

✏️ **Write your project goal below:**

L'objectif est de créer une stratégie d'investissement sur les actions américaines qui ajuste chaque semaine le niveau d'investissement selon les prévisions de trois modèles (AE-MLP, Random Forest et XGBoost).

Le but est de suivre le marché tout en limitant les pertes, notamment pendant les périodes de forte volatilité. La stratégie cherche à réduire le risque sans forcément obtenir un meilleur rendement que le marché.

---

# 4. Task Definition

📌 **Instructions:**  
Define the **machine learning or data analysis task**.

Specify:

- **Task Type:** (classification, regression, clustering, etc.)
- **Input:** What data is used as input
- **Output:** What the model predicts
- **Evaluation Metric:** How performance will be measured

✏️ **Fill in the following:**

- **Task Type:**  Prévoir si les actions américaines vont monter ou baisser la semaine suivante. La probabilité obtenue permet ensuite d’ajuster le niveau d’investissement de la stratégie.
- **Input Variables:**  5 variables hebdomadaires, connues à la fin de la semaine "vol_abs" (valeur absolue du rendement hebdomadaire (volatilité réalisée)); "skew8" (asymétrie des rendements sur 8 semaines); "MOV" (volatilité implicite du marché obligataire) ; "Rho"(corrélation actions/obligations); "YSS" (risque systémique)
PS : Porte macro utilise en plus le chômage (UN) et les taux 10 ans et 2 ans (Y10, Y02).
- **Target Variable:**  "y" = 1 si le rendement logarithmique de la semaine suivante est positif, 0 sinon (58,1 % de semaines à la hausse).
- **Evaluation Metric(s):**
-> Prédiction : AUC, log-loss et accuracy.
-> Stratégie : Sharpe, rendement et volatilité annualisés, drawdown maximal, pertes en forte volatilité et en crise (2000-2002, 2008, Covid).

Les résultats sont évalués uniquement sur les données de test, avec une validation dans le temps (walk-forward)

---

# 5. Dataset Description

📌 **Instructions:**  
Describe the dataset used in the project.

❗ Do **not simply name the dataset**. Instead explain its structure and contents.

On a un document appelé Market Data ('market_data.xlsx'), avec 2 feuilles ( US, Legend).
On a 1936 observations hebdomadaires, commençant en 1988 jusqu'à 2025, avec un pas régulier de 7 jours et sans doublon.
On a 30 variables différentes (qui représente des signaux économique et du marché). Dont celle qui nous importe "MKT" (utilisé pour calculer les rendements).
Données utilisées : MKT (Niveau de l'indice), MOV (Volatilité implicite obligataire),Rho (Corrélation action/obligation),YSS (risque systémique) ,UN (Chômage) ,Y10 et Y2 (tx 10 ans & 2 ans)
PS : Les premières semaines ne sont plus exploitables à cause du skew8 sur 8 semaines.

---

## Dataset Overview

Provide general information about the dataset.

Fill in:

- **Number of samples:**  1936 observations hebdomadaires (entre 1988 et 2025), dont 1 927 exploitables après le calcul de "skew8"
- **Number of features:** 30 variables dans le fichier. Les modèles en utilisent 5 seulement (voir au dessus) dont 2 calculés (vol_abs & skew8)
- **Target variable:** Pour la variable cible : "y" = 1 si le rendement logarithmique de la semaine suivante est positif, 0 sinon.
- **Data source:** Refinitiv Datastream

---

## Feature Description

📌 **Instructions:**  
List and describe the most important variables.

Example table:

| Feature | Description | Type |
|------|------|------|
| age | Age of individual | Numerical |
| income | Annual income | Numerical |
| gender | Gender category | Categorical |

✏️ **Insert your feature description table here**

| Feature | Description | Type |
|------|------|------|
| vol_abs | Valeur absolue du rendement hebdomadaire de l'indice (volatilité réalisée). Calculée à partir de _MKT. | Numérique continue |
| skew8 | Asymétrie des rendements hebdomadaires sur 8 semaines glissantes. Calculée à partir de _MKT. | Numérique continue |
| MOV | Volatilité implicite du marché obligataire. Colonne du fichier. | Numérique continue |
| Rho | Corrélation entre actions et obligations. Colonne du fichier. | Numérique continue |
| YSS | Indicateur de risque systémique. Colonne du fichier. | Numérique continue |
| rec_flag | Alerte récession : le chômage (UN) est au-dessus de sa moyenne sur 26 semaines (Décalée de 5 semaines). Utilisée par la porte macro seulement. | Binaire (0/1) |
| inv_curve | Alerte courbe des taux inversée : Y10 − Y02 < 0. Utilisée par la porte macro seulement. | Binaire (0/1) |


---

## Target Variable

📌 **Instructions:**  
Explain what the model is trying to predict.

Include:

- Variable name
- Meaning
- Possible values (if classification)

✏️ **Write your explanation here**

Le nom de la variable est y. Elle permet de déterminer le sens du rendement logarithmique des actions américaines la semaine suivante. Donc prédit à la fin de chaque semaine la probabilité que le marché monte la semaine d'après. Si y = 1 : le rendement de la semaine suivante est > 0 ( donc hausse). Si y = 0 : le rendement de la semaine suivante est < 0 ( donc baisse).
On remarque que les classes sont légèrement déséquilibrées. Plus de hausse que de baisse. Un modèle qui prédirait toujours « hausse » aurait donc déjà un taux de réussite supérieur à 50 %. C'est pourquoi on juge aussi les modèles avec l'AUC (référence 0,50) et la log-loss, pas seulement avec la précision.

---

## Data Types

📌 **Instructions:**  
Describe the types of variables present in the dataset.

Examples:

- Numerical
- Categorical
- Ordinal
- Text
- Time-series

✏️ **Describe the column types here**

->Données qui sont hebdomadaires, avec une colonne "Date" à pas régulier de 7 jours. L'ordre des observations compte puisqu'on ne mélange jamais les semaines et la validation respecte le temps (walk-forward).
Toutes les variables utilisées par le modèle sont numérique continu ( vol_abs;skew8;MOV;Rho;YSS;UN;Y10 et Y02).
La cible est binaire (0/1) ainsi que les deux alertes de la porte macro.
Les autres types de variables tel que Texte, catégorielles... on n'en a pas.
PS: Certaines variables sont des niveaux (tx) et d'autres sont des variations annuelles (UN..)

---

## Data Distribution

📌 **Instructions:**  
Describe important distribution characteristics.

Examples:

- Class balance or imbalance
- Skewed numerical variables
- Range of key features

✏️ **Describe the data distribution here**
- vol_abs (valeur absolue du rendement)-> très étalée vers la droite. La médiane est de 0,012 pour une moyenne de 0,016, et la plupart des semaines restent sous 0,05. Quelques semaines extrêmes montent jusqu'à 0,196.
En gros une semaine typique bouge d'environ 1,2 %, mais quelques semaines extrêmes montent jusqu'à environ 20 %

- skew8 (asymétrie sur 8 semaines)-> en forme de cloche, centrée autour de 0 (moyenne −0,05, médiane −0,07), de −1,82 à 2,07. C'est la variable la plus symétrique.
En moyenne, les fortes hausses et les fortes baisses sont équilibrées, mais leur fréquence varie selon les périodes.

- MOV (volatilité implicite obligataire)-> une seule bosse autour de 94 (médiane 93,8), de 37 à 264,6, avec une queue à droite : les valeurs au-dessus de 150 sont rares.
Le niveau moyen est autour de 94, avec des périodes calmes (37) et des pics de stress pouvant atteindre 265.

- Rho (corrélation actions/obligations)-> pas de forme en cloche. Les valeurs sont réparties sur toute l'étendue, de −0,75 à 0,70, avec un pic vers −0,25.
La corrélation entre les actions et les obligations varie selon les périodes : elles évoluent parfois en sens inverse, parfois dans le même sens.
  
- YSS (risque systémique)-> étalée vers la droite. La médiane est de 0,073 pour une moyenne de 0,112, la plupart des valeurs sont sous 0,2, et quelques pics montent jusqu'à 0,79.
Le risque est le plus souvent faible, avec quelques pics de forte tension

---

## Data Quality

📌 **Instructions:**  
Mention any issues found in the dataset.

Examples:

- Missing values
- Outliers
- Imbalanced classes
- Duplicate entries

✏️ **Describe any data quality issues here**

Valeur manquantes : aucune dans les données de départ.
Pas de doublon que ce soit en date ou en ligne. Les dates sont espacées de 7 jours.
Concernant les perte de données, les 8 premières semaines sont retirées pour calculer la skew8.
Il y a quelques valeurs qui sont très élevées en période de stress (pour Vol_abs,MOV,YSS). Elles sont conservées car elles reflètent les conditions réelles du marché.
Pour la répartition des classes, les semaines de hausse sont légèrement plus nombreuses que celles de baisse.
Et la fréquence des données sont mixtes. Même si certaines variables macroéconomique tel que le chômage (UN) sont publiées moins souvent.Elles sont donc décalées pour éviter d'utiliser des données qui n'étaient pas encore disponibles.

---

# 6. Data Preprocessing

📌 **Instructions:**  
Explain the preprocessing steps applied before modeling.

Examples:

- Handling missing values
- Removing duplicates
- Encoding categorical variables
- Normalizing or scaling features
- Feature engineering

For each step briefly explain **why it was necessary**.

✏️ **Describe your preprocessing steps here**
1. Chargement et tri chronologique : lecture de la feuille US, tri par date et suppression des espaces dans les noms de colonnes. l’ordre du temps doit être strict (pour ne jamais utiliser le futur) et certains noms de colonnes contiennent des espaces.
2. Rendement logarithmique : mkt_ret = différence du log de _MKT.on travaille sur des variations de prix comparables dans le temps, pas sur le niveau de l’indice.
3. Création de vol_abs et skew8 : valeur absolue du rendement, et asymétrie des rendements sur 8 semaines glissantes. Le but est de mesurer l’agitation récente et le risque de baisse brutale.
4. Suppression des premières semaines : les 8 premières lignes sont retirées (1 936 lignes, puis 1 928). En effet le skew8 ne peut pas être calculée avant d’avoir 8 semaines de rendements.
5. Variables de la porte macro :
– rec_flag : le chômage UN dépasse sa moyenne sur 26 semaines de plus de 0,003, décalé de 5 semaines.
– inv_curve : Y10 − Y02 < 0, décalé d’une semaine.
– Les valeurs manquantes créées par les décalages sont remplacées par 0.
Ces informations sont publiées avec retard, et les décalages évitent d’utiliser une donnée pas encore connue.
6. MOV, Rho, YSS sans décalage: on suppose ces séries de marché connues à la clôture de la semaine. C’est une hypothèse, discutée dans les limites.
7. Standardisation (AE-MLP seulement) : StandardScaler ajusté sur la période d’entraînement uniquement car les variables ont des échelles très différentes (MOV autour de 94, vol_abs autour de 0,016), et un ajustement limité à l’entraînement évite toute fuite d’information. Random Forest et XGBoost utilisent les valeurs brutes, car les arbres n’ont pas besoin de standardisation.
8. Cible : y = 1 si le rendement de la semaine suivante est positif, 0 sinon. Aucune imputation, aucun encodage de variable catégorielle et aucune suppression de doublons n’ont été nécessaires : le fichier est complet et entièrement numérique.

# 7. Modeling Approach

📌 **Instructions:**  
Explain how you solved the problem.

Chaque semaine, les modèles prévoient la probabilité d'une hausse des actions américaines. Cette probabilité permet de fixer le niveau d'investissement entre 0 et 100 %, en tenant compte des règles de gestion du risque et d'une volatilité cible de 12 %.

Les trois modèles (AE-MLP, Random Forest et XGBoost) sont comparés sur les mêmes données et avec les mêmes règles. Les tests respectent l'ordre chronologique pour éviter toute utilisation d'informations futures.

---

## Chosen Models

List the models or algorithms used.

Examples:

- Linear Regression
- Logistic Regression
- Random Forest
- Gradient Boosting
- Neural Networks

✏️ **List and describe the models used**

- AE-MLP (réseau de neurones) : un autoencodeur réduit le nombre de variables (vol_abs et skew8). Les résultats sont ensuite utilisés par un réseau de neurones pour prévoir la probabilité d'une hausse.

- Random Forest : utilise 300 arbres de décision pour faire ses prévisions à partir des 5 variables.

- XGBoost : utilise plusieurs arbres de décision qui se corrigent progressivement pour améliorer les prévisions.

- Régression logistique (porte macro) : utilise rec_flag et inv_curve pour évaluer si le contexte économique est favorable. Elle sert uniquement à contrôler le niveau de risque, et non à prévoir le marché.

---

## Modeling Strategy

📌 **Instructions:**  
Explain:

- Why you selected these models
- Whether you used a baseline model
- If hyperparameter tuning was performed
- Whether cross-validation was used

✏️ **Explain your modeling strategy**

- Choix des modèles :

  L'AE-MLP reprend une approche basée sur un article de référence. Il réduit d'abord le nombre de variables avant de faire ses prévisions.

  Random Forest et XGBoost sont des modèles à base d'arbres. Ils permettent de comparer des méthodes plus simples au réseau de neurones.

-Les trois modèles utilisent les mêmes données pour faciliter la comparaison.
- Modèles de référence (baseline) :
- Pour la stratégie, les résultats sont comparés à un investissement à 100 % sur le marché et à une stratégie avec une volatilité cible de 12 %.
- Pour les prévisions, des résultats de référence sont aussi calculés : une probabilité constante et une prédiction toujours à la hausse.

  
- Réglage des paramètres : oui, les paramètres sont testés avec plusieurs combinaisons pour trouver les meilleurs résultats. Le choix se fait à partir de la log-loss sur une première période de validation. Le seuil de décision est ensuite choisi sur une deuxième période.

- Validation croisée : pas de validation classique, car elle mélangerait les données passées et futures. Nous utilisons une méthode walk-forward qui respecte l'ordre des dates. Les modèles sont entraînés sur au moins 5 ans de données, puis testés sur des périodes de 52 semaines. Deux périodes de validation servent à régler les paramètres et le seuil de décision.

Le ratio de Sharpe est calculé uniquement sur les données de test. Il n'est pas utilisé pour entraîner les modèles.










---

## Evaluation Metrics

📌 **Instructions:**  
Specify the metrics used to evaluate model performance.

Examples:

- Accuracy
- Precision / Recall
- F1-score
- ROC-AUC
- Mean Absolute Error
- RMSE

Also explain **why these metrics are appropriate**.

✏️ **Describe your evaluation metrics**

• Prédiction :

– AUC : mesure si le modèle classe mieux les semaines de hausse que le hasard (0,50). Elle ne dépend pas du seuil.

– Log-loss : mesure la qualité des probabilités, comparée à un prédicteur constant.

– Accuracy : comparée à « toujours hausse », car les classes ne sont pas équilibrées. L’accuracy équilibrée sert à choisir le seuil.

• Stratégie :

– Sharpe, rendement et volatilité annualisés : performance ajustée du risque.

– Drawdown maximal : la pire perte cumulée. 

– Semaines de forte volatilité (20 % les plus agitées) et crises (2000-2002, 2008, Covid 2020) : pertes dans les périodes de stress.

Pourquoi ces métriques : l’objectif est de maîtriser le risque, pas de battre le marché. On regarde donc à la fois la qualité de la prédiction et le comportement de la stratégie dans les mauvaises périodes.

# 8. Project Structure

📌 **Instructions:**  
Explain how the repository is organized.


If you added additional folders, explain them.
Projet-Machine-Learning/

├── data/ # fichier de données (market_data.xlsx)

├── docs/ # présentation PowerPoint

├── notebooks/ # exploration des données, Random Forest, XGBoost

├── selected_approach/ # modèle principal : AE-MLP (Projet_ML_sklearn.ipynb)

├── src/ # dossier du projet de base

├── requirements.txt # dépendances Python

# 9. Installation

📌 **Instructions:**  
Explain how to install project dependencies.

Example:

Les notebooks s’ouvrent avec Jupyter (jupyter notebook). Ils lisent market_data.xlsx :
placez le fichier à l’emplacement attendu par le notebook (voir la ligne
pd.read_excel(...)).
