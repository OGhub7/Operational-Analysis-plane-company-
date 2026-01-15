# ✈️ Optimisation des Revenus & Stratégie Prix : Le Marché Aérien Indien

## 📖 Le "Case Study" : Pourquoi votre billet d'avion est-il plus cher aujourd'hui ?
Imaginez deux passagers assis côte à côte sur le vol Delhi-Mumbai. L'un a payé **5 000 ₹**, l'autre **45 000 ₹**. Pourquoi une telle différence ? 

Ce projet n'est pas qu'une simple analyse de données ; c'est une immersion dans les coulisses du **Revenue Management**. À travers l'étude de 300 000 vols, j'ai cherché à percer les secrets des algorithmes qui dictent les prix. Ma mission : transformer des données brutes en une stratégie actionnable pour maximiser le remplissage tout en protégeant les marges.

---

## 📌 Sommaire
1. [Objectifs Business](#objectifs-business)
2. [Stack Technique](#stack-technique)
3. [Analyses & Storytelling](#analyses--storytelling)
4. [Modélisation & Performance](#modélisation--performance)
5. [Structure du Dossier](#structure-du-dossier)
6. [Synthèse & Recommandations](#synthèse--recommandations)

---

## 🚀 Objectifs Business
1. **Décoder la Tarification Dynamique :** Identifier le "point d'inflexion" où l'urgence d'achat fait exploser les prix.
2. **Segmentation Stratégique :** Comparer les modèles économiques des compagnies Low-Cost vs Full-Service.
3. **Aide à la décision :** Créer un modèle prédictif capable d'estimer le "Juste Prix" avec 98% de précision.

## 🛠️ Stack Technique
* **Langage :** Python 3.x
* **Analyse :** Pandas, Numpy
* **Visualisation :** Matplotlib, Seaborn
* **Machine Learning :** Scikit-Learn (Random Forest Regressor)

---

## 📊 Analyses & Storytelling

### 1. La traque du point d'inflexion
Pour une compagnie, chaque siège vide au décollage est une perte sèche. Nous avons identifié que la psychologie du voyageur change radicalement à **J-15**. C'est ici que l'urgence prend le pas sur le budget.

![Courbe de réservation](./img/courbe_prix.png)
*Graphique 1 : La courbe de Yield Management montrant l'accélération tarifaire à l'approche du départ.*

### 2. L'IA au service de l'expertise
L'œil humain voit une tendance, mais le **Random Forest** calcule l'impact combiné de chaque variable. Notre modèle confirme que la classe de voyage et la durée du vol sont les piliers de la stratégie de prix.

![Importance des variables](./img/importance_variables.png)
*Graphique 2 : Hiérarchie des facteurs d'influence sur le prix final du billet.*

---

## 💡 Synthèse & Recommandations Business

### Pour la Direction Commerciale (Yield Management) :
* **Ajustement Dynamique :** Automatiser les hausses de tarifs dès le seuil critique de **J-15**.
* **Levier Duration :** La durée du vol est un prédicteur de prix plus puissant que la destination. Les vols longs offrent une plus grande marge de manœuvre.

### Pour la Stratégie Marketing :
* **Upselling :** Proposer des surclassements à **J-7**, moment où l'écart de prix entre l'Economy et la Business devient un argument de vente pour le confort.
* **Early Bird :** Inciter les clients "Loisirs" à réserver **20 jours à l'avance** pour garantir le remplissage de base.

---

## 📁 Structure du Dossier
```text
├── data/
│   └── Clean_Dataset.csv      # Jeu de données source (300k vols)
├── img/                       # Graphiques exportés pour le rapport
├── notebooks/
│   └── Analyse_Pricing.ipynb  # Notebook complet (Code & Insights)
└── README.md                  # Présentation du projet