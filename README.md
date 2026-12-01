# Analyse des joueurs EA Sports FC 24

Mini-projet de Data Mining (thématique « Sport et performance ») sur les 18 350 joueurs du jeu EA Sports FC 24.

**Objectifs**
1. **Régression** : prédire la valeur marchande (`value_eur`) d'un joueur à partir de ses attributs.
2. **Clustering** : découvrir des profils de joueurs à partir de leurs compétences, puis les comparer aux postes réels.

**Résultats principaux**
- Modèle final XGBoost (cible log, hyperparamètres optimisés, variables créées) : R² = 0,979 et erreur relative médiane de 2,8 % sur le jeu de test, contre 107 % pour la régression linéaire de référence.
- K-Means sur les profils centrés (style de jeu sans effet de niveau) : 4 rôles (avant-centres, défenseurs centraux, milieux offensifs et ailiers, latéraux et récupérateurs).

## Données

Les données ne sont pas incluses dans le dépôt. Téléchargez-les sur Kaggle :

https://www.kaggle.com/datasets/stefanoleone992/ea-sports-fc-24-complete-player-dataset

Placez ensuite `male_players.csv` dans un dossier `archive/` à la racine du projet :

```
archive/male_players.csv
projet_fifa.ipynb
```

## Lancer le notebook

```bash
pip install pandas scikit-learn xgboost seaborn scipy notebook
python -m notebook
```

Ouvrez `projet_fifa.ipynb` puis *Run → Run All Cells* (environ 10 minutes sur 8 cœurs).
