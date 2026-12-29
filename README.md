# CreditScore

Estimer le risque qu'un emprunteur connaisse un retard de paiement de 90 jours ou plus dans les deux ans.

## Données

150 000 emprunteurs avec la cible `SeriousDlqin2yrs` (`cs-training.csv`), décrits par 10 variables : âge, revenu, personnes à charge, endettement, crédits en cours et historique des retards. La cible est très déséquilibrée (environ 6,7 % de défauts).

## Démarche

1. **Exploration** : distributions, taux de défaut par tranche, valeurs manquantes et aberrantes, corrélations.
2. **Nettoyage** : remplacement des valeurs manquantes, des codes 96/98 et des valeurs extrêmes par la médiane.
3. **Modélisation** : découpage 75 % / 25 %, comparaison de 4 modèles par validation croisée (5 plis).
4. **Interprétation** : analyse SHAP.

## Résultats

| Modèle | AUC (validation croisée) |
|---|---|
| **Forêt aléatoire** | **0,858 ± 0,004** |
| XGBoost | 0,855 ± 0,005 |
| Régression logistique | 0,852 ± 0,004 |
| Arbre de décision | 0,837 ± 0,005 |

La forêt aléatoire (`max_depth=8`) est retenue, de peu devant les autres modèles. Sur les données de test :

- AUC : **0,871** (Gini : **0,74**)
- au seuil de 0,5 : **80 %** des défauts détectés, avec une précision de **21 %**

L'utilisation du crédit et les retards de paiement sont les variables les plus influentes.

## Limites

- Seuil de décision non optimisé.
- Scores non calibrés : ce ne sont pas des probabilités réelles de défaut.
- Valeurs de remplacement calculées avant le découpage.
- Données de test consultées pendant les premiers essais.

## Lancer le projet

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost shap jupyter
jupyter notebook notebook.ipynb
```
