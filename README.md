# Analyse des joueurs EA Sports FC 24

**Prédire la valeur marchande d'un joueur et découvrir son rôle à partir de ses seules compétences.** Projet de Data Mining (thématique « Sport et performance ») mené sur les 18 350 joueurs du jeu EA Sports FC 24.

![Aperçu du notebook : comparaison des modèles et valeurs prédites](docs/images/mockup.jpg)

| R² (test) | Erreur relative médiane | Erreur absolue moyenne | Joueurs de test |
|:-:|:-:|:-:|:-:|
| **0,979** | **2,8 %** | **0,12 M€** | 3 650 |

*Modèle final XGBoost. La régression linéaire de référence a une erreur relative médiane de 107 %.*

## Sommaire

- [Objectifs](#objectifs)
- [Démarche](#démarche)
- [Résultats : valeur marchande](#résultats--valeur-marchande)
- [Résultats : profils de joueurs](#résultats--profils-de-joueurs)
- [Lancer le projet](#lancer-le-projet)
- [Structure du projet](#structure-du-projet)
- [Limites](#limites)

## Objectifs

1. **Régression** : prédire la valeur marchande (`value_eur`) d'un joueur à partir de ses attributs.
2. **Clustering** : découvrir des profils de joueurs à partir de leurs compétences, puis les comparer aux postes réels.

## Démarche

1. **Exploration** : valeurs manquantes, distribution de la cible, corrélations.
2. **Prévention des fuites de données** : `release_clause_eur` et `wage_eur` sont exclues, car elles découlent presque directement de la valeur.
3. **Pré-traitements comparés** : cible brute ou logarithmique, imputation, normalisation, encodage.
4. **Modélisation** : six algorithmes évalués en validation croisée à 5 plis, puis optimisation des hyperparamètres et création de variables.
5. **Évaluation finale** : une seule fois, sur un jeu de test jamais utilisé auparavant.

## Résultats : valeur marchande

| Modèle (cible log, validation croisée) | R² | MAPE | MAE |
|---|:-:|:-:|:-:|
| **XGBoost** | **0,986** | 3,9 % | **0,14 M€** |
| Random Forest | 0,974 | **3,7 %** | 0,16 M€ |
| Arbre de décision | 0,957 | 5,0 % | 0,24 M€ |
| Ridge | 0,760 | 16,6 % | 0,60 M€ |
| Régression linéaire | 0,759 | 16,6 % | 0,60 M€ |
| KNN (k = 10) | 0,705 | 30,9 % | 1,03 M€ |

Les gains viennent d'abord de la transformation logarithmique de la cible, puis du passage aux arbres boostés, et enfin des variables créées (marge de progression, années de contrat restantes, interaction note × jeunesse).

![Évolution des scores au fil des itérations](docs/images/iterations_regression.png)

La valeur dépend avant tout de la note globale et du potentiel :

<p align="center"><img src="docs/images/importance_variables.png" alt="Importance des variables" width="560"></p>

## Résultats : profils de joueurs

Un premier K-Means regroupait surtout les joueurs par **niveau**. En centrant chaque joueur sur sa propre moyenne, il ne reste que son **style de jeu**, et quatre rôles apparaissent, sans que le poste soit fourni au modèle :

| Profil | Joueurs | Postes dominants |
|---|:-:|---|
| Avant-centres | 2 621 | ST (86 %) |
| Défenseurs centraux | 3 333 | CB (87 %) |
| Milieux offensifs et ailiers | 3 759 | CAM, LM, RM |
| Latéraux et milieux récupérateurs | 6 504 | CM, CDM, LB, RB |

![Postes réels et attributs discriminants de chaque profil](docs/images/clusters_style.png)

## Lancer le projet

**1. Récupérer le code**

```bash
git clone https://github.com/aminecharro01/fifa-data-mining.git
cd fifa-data-mining
pip install pandas scikit-learn xgboost seaborn scipy notebook
```

**2. Télécharger les données.** Elles ne sont pas incluses dans le dépôt. Téléchargez le [jeu de données Kaggle](https://www.kaggle.com/datasets/stefanoleone992/ea-sports-fc-24-complete-player-dataset) et placez `male_players.csv` dans un dossier `archive/` à la racine du projet.

**3. Exécuter le notebook**

```bash
python -m notebook
```

Ouvrez `projet_fifa.ipynb`, puis *Run → Run All Cells* (environ 10 minutes sur 8 cœurs). Les résultats sont aussi lisibles directement sur GitHub, sans rien exécuter.

## Structure du projet

```
├── projet_fifa.ipynb     Analyse complète, avec résultats et interprétations
├── docs/images/          Figures utilisées dans ce README
└── archive/              Données Kaggle (à télécharger, non versionnées)
```

## Limites

- La valeur marchande est celle **calculée par le jeu**, pas un prix de transfert réel : le modèle retrouve en grande partie une formule interne.
- Les profils forment un **continuum** plutôt que des groupes nettement séparés (silhouette ≈ 0,18).

## Auteur

**Amine Charro**, 5ᵉ année Ingénierie Informatique et Réseaux, EMSI Rabat, année universitaire 2026–2027.
