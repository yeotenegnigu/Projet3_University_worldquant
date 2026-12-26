# Projet 3 — Séries temporelles : qualité de l'air à Nairobi

Notebook Jupyter (traduit en français) du Projet 3 du cours de science des données WorldQuant University.
Il suit un fil unique : partir de données de capteurs PM2.5 stockées dans **MongoDB**, puis construire et comparer des modèles de prévision de séries temporelles.

> Le texte pédagogique (cellules markdown) est en français ; le code, les noms de variables et les commentaires du code sont ceux de l'original, laissés intacts.

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `Projet3_series_temporelles_complet_FR.ipynb` | Notebook complet, 4 leçons |
| `README.md` | Ce fichier |

## Plan du notebook

| Partie | Leçon | Ce que vous y trouverez |
|---|---|---|
| 1 | Data Wrangling avec MongoDB | SQL vs MongoDB, symbole `$`, index sur l'horodatage, `pymongo`, pipelines d'agrégation, fonction réutilisable `wrangle_data()` enregistrée dans `mongo_wrangle.py` |
| 2 | Régression linéaire sur séries temporelles | Variable décalée `lag_1`, découpage chronologique 80/20, référence par persistance, `LinearRegression`, MAE / RMSE / R² |
| 3 | Modèles autorégressifs (AR) | ACF et PACF, choix de l'ordre `p`, `statsmodels.AutoReg`, validation walk-forward, comparaison par AIC / BIC |
| 4 | Modèles ARMA et comparaison | Composante moyenne mobile (MA), `ARIMA(p, 0, q)`, AIC / BIC, tableau comparatif final |

## Prérequis

- Python 3.10 ou plus (le notebook a été exécuté avec Python 3.13)
- Bibliothèques :

```bash
pip install pymongo pandas numpy matplotlib scikit-learn statsmodels jupyter
```

## Données et environnement

Le notebook se connecte à une instance **MongoDB** (base `air-quality`, collection `nairobi`) fournie par l'environnement du cours.

- L'adresse IP (`host = "192.110.227.2"`) est propre à la session du cours : **remplacez-la par celle de votre instance** avant d'exécuter les cellules.
- Le notebook importe deux modules qui viennent de l'environnement du cours et **ne sont pas inclus dans ce dépôt** : `load_mongo_data` (chargement des données Nairobi dans MongoDB) et `course_setup`. Sans eux, les cellules de connexion ne s'exécuteront pas hors de la plateforme.
- Le fichier `mongo_wrangle.py` est généré par le notebook lui-même (cellule `%%writefile` de la Leçon 1) ; exécutez la Partie 1 avant les suivantes.

## Utilisation

```bash
git clone <url-de-votre-depot>
cd <nom-du-depot>
jupyter notebook Projet3_series_temporelles_complet_FR.ipynb
```

Exécutez les cellules dans l'ordre, de la Partie 1 à la Partie 4.

## Points d'attention

- La validation walk-forward de la Leçon 3 n'utilise que 30 prédictions pour des raisons de temps de calcul ; de petites différences de MAE entre ordres AR relèvent du bruit.
- Dans la Leçon 4, le tableau comparatif final contient des valeurs **estimées** pour les Leçons 2 et 3 (marquées d'un astérisque) : il est illustratif, pas statistiquement rigoureux.

## Auteur

Yeo Tenegnigui — Master 1 Data Science, INPHB-IDSI (Côte d'Ivoire)
GitHub : [yeotenegnigu](https://github.com/yeotenegnigu)
