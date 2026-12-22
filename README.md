# Analyse d'alarmes d'un parc éolien

Projet personnel en cours : explorer, nettoyer et classer les alarmes
de 6 éoliennes, pour mieux comprendre leurs arrêts.

## Objectifs

1. Analyser la qualité des alarmes et leurs statistiques
2. Classer automatiquement les alarmes par famille, à partir de leur texte
3. Relier les alarmes aux arrêts forcés dans les 24 à 48 h qui suivent

## Avancement

- [x] Exploration des données
- [x] Nettoyage et étiquetage
- [ ] Comparaison de méthodes de classification
- [ ] Lien entre alarmes et arrêts forcés

## Technologies utilisées

| Outil | Utilisation |
|---|---|
| Databricks (Free Edition) | Notebooks, stockage des fichiers, visualisations |
| PySpark | Lecture, nettoyage, agrégations, jointures |
| Delta Lake | Enregistrement des tables nettoyées |
| Python | Langage du projet |
| Git / GitHub | Partage du code |

Le volume de données tiendrait dans Pandas : PySpark et Databricks
ont été choisis pour apprendre ces outils.

## Données

- Parc de Kelmarsh (Royaume-Uni), 6 éoliennes Senvion MM92
- 18 fichiers d'alarmes, de 2016 à 2018 : 133 114 lignes
- 129 077 lignes après nettoyage

Les données brutes ne sont pas dans ce dépôt. Elles sont disponibles sur
[Zenodo](https://doi.org/10.5281/zenodo.16807551).

## Premiers résultats

- **97 % des lignes sont de simples informations.** Le nombre de lignes est
  multiplié par 5 entre 2016 et 2018, mais le nombre d'arrêts reste stable
  (751 en 2016, 733 en 2018).
- **Les arrêts les plus fréquents ne sont pas des pannes.** En 2016, le test
  des batteries représente environ un tiers des arrêts.
- **La plupart des arrêts forcés sont courts.** En 2016, la médiane est
  d'environ 20 minutes et la moyenne de 8 heures.
- **Le début de 2016 est atypique.** Plus de 80 % des heures d'arrêt forcé
  de l'année datent de janvier et février, avant la fin de la construction.
  L'analyse commence donc en mai 2016.

## Familles d'alarmes

Règle choisie : classer selon la pièce touchée.
73 messages différents (arrêts et avertissements) ont été étiquetés.

| Famille | Messages différents | Alarmes |
|---|---|---|
| Mécanique | 23 | 793 |
| Pales | 13 | 1 012 |
| Électrique | 13 | 507 |
| Capteurs | 11 | 129 |
| Vent et tour | 9 | 135 |
| Humain | 4 | 378 |

## Limites

- Il n'y a pas de journal de pannes : les arrêts forcés servent de substitut,
  mais certains sont décidés par une personne.
- L'étiquetage a été fait avec l'aide d'une IA, sans expert éolien.
- 73 messages, c'est peu pour entraîner un modèle, et les familles sont
  déséquilibrées.
- Des alarmes peuvent se chevaucher : les heures additionnées peuvent être
  comptées plusieurs fois.

## Organisation

```
notebooks/
  01_exploration.ipynb
  02_nettoyage.ipynb
data/
  etiquettes.csv
```

## Source et licence des données

Kelmarsh wind farm data, Cubico, licence CC BY 4.0,
https://doi.org/10.5281/zenodo.16807551.
Les données ont été filtrées, nettoyées et étiquetées pour ce projet.

## Auteure

Hanaa, élève ingénieure en informatique (ENSIM Le Mans / ENSIAS Rabat)
