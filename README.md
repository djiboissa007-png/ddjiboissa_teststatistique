# Test technique Data Scientist : prédiction du churn

Le but : comprendre pourquoi les abonnés d'une plateforme de streaming résilient, et prédire la probabilité de résiliation de chacun pour le mois suivant.

## Fichiers

- `notebook.ipynb` : toute l'analyse (qualité des données, campagne de rétention, support, modèle, prédictions)
- `predictions.csv` : la probabilité de résiliation des 6 000 clients du test
- `note_synthese.pdf` : note d'une page pour un public non technique
- `requirements.txt` : les bibliothèques Python à installer
- `data/` : `train.csv`, `test.csv` et `data_descriptions.csv` (fournis avec le sujet)

## Environnement

J'ai travaillé avec Python 3.14.3 sous Windows, dans VS Code (notebook Jupyter). Je n'ai pas testé d'autres versions de Python.

## Installation

Dans un terminal, depuis le dossier du projet :

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Sur Mac ou Linux, la deuxième ligne devient `source .venv/bin/activate`.

## Exécution

1. Ouvrir `notebook.ipynb` dans VS Code.
2. Choisir le kernel `.venv` en haut à droite.
3. Cliquer sur Restart, puis Run All.

Le notebook lit les fichiers dans `data/` et réécrit `predictions.csv`. Il s'exécute en quelques minutes. La graine aléatoire est fixée à 42 pour retrouver les mêmes résultats à chaque exécution.

## Ce que j'ai fait

1. **Données** : une seule ligne par client (25 300 lignes pour 25 000 clients). Les valeurs impossibles (999.99, montants et heures négatifs) sont mises en manquant. Les écritures de `PaymentMethod` sont uniformisées.
2. **Valeurs manquantes** : l'absence de `UserRating` est liée au churn, donc j'ai ajouté un indicateur. Pour `WatchlistSize`, ce n'est pas le cas. Pour `LastMonthSupportWaitMin`, le manque veut dire « aucun ticket ».
3. **Campagne de rétention** : à première vue elle semble moins bonne, mais c'est un effet de l'ancienneté (paradoxe de Simpson). À ancienneté comparable, elle réduit le churn.
4. **Support** : l'attente est plus longue chez ceux qui partent (test de Mann-Whitney, car la distribution n'est pas normale).
5. **Variables écartées** : `BillingSyncFlag` (elle donne la réponse, car elle vient de la clôture comptable), `CustomerID` et `SnapshotDate`.
6. **Modèles** : régression logistique d'abord, puis forêt aléatoire, gradient boosting et LightGBM. Validation dans le temps, avec novembre-décembre gardés pour le contrôle final. Modèle retenu : LightGBM.

## Résultats (contrôle novembre-décembre 2025)

- Régression logistique : AUC-ROC 0,80 et PR-AUC 0,46
- LightGBM : AUC-ROC 0,82 et PR-AUC 0,51

Seuil retenu : 0,23, soit 64 % des départs détectés et 43 % de précision. Avec le seuil de 0,5, on détecte seulement 27 % des départs.
