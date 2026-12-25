# Analyse d'alarmes d'un parc éolien

Projet personnel : explorer, nettoyer et classer les alarmes de 6 éoliennes,
puis chercher si les avertissements annoncent les arrêts graves.

![Tableau de bord des alarmes](power_bi/tableau_de_bord.png)

## Résultats en bref

- **Classification** : un LLM et des règles simples classent bien les alarmes
  par famille (F1-macro de 0,92), mieux qu'un modèle TF-IDF (0,77).
- **Lien avec les arrêts** : les avertissements ne suffisent pas à annoncer
  les arrêts graves. 26 incidents sur 30 n'en ont aucun dans les 48 h
  précédentes.

## Technologies utilisées

| Outil | Utilisation |
|---|---|
| Databricks (Free Edition) | Notebooks, stockage, visualisations |
| PySpark | Lecture, nettoyage, agrégations, jointures, fenêtres |
| Delta Lake | Enregistrement des tables |
| pandas, scikit-learn | TF-IDF, régression logistique, validation croisée |
| LLM (`ai_classify` de Databricks) | Classification à partir du texte |
| Power BI | Tableau de bord interactif |
| Git / GitHub | Partage du code |

Le volume de données tiendrait dans pandas : PySpark et Databricks
ont été choisis pour apprendre ces outils.

## Données

- Parc de Kelmarsh (Royaume-Uni), 6 éoliennes Senvion MM92
- 18 fichiers d'alarmes, de 2016 à 2018 : 133 114 lignes
- 129 077 lignes après nettoyage, dont 2 955 arrêts et avertissements

Les données brutes ne sont pas dans ce dépôt. Elles sont disponibles sur
[Zenodo](https://doi.org/10.5281/zenodo.16807551).

## 1. Exploration et nettoyage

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

## 2. Classification des alarmes

73 messages différents ont été étiquetés en 6 familles, avec une règle :
classer selon la pièce touchée.

| Famille | Messages différents | Alarmes |
|---|---|---|
| Pales | 13 | 1 012 |
| Mécanique | 23 | 793 |
| Électrique | 13 | 507 |
| Humain | 4 | 378 |
| Vent et tour | 9 | 135 |
| Capteurs | 11 | 129 |

Trois méthodes ont été comparées :

| Méthode | Bonnes réponses | F1-macro |
|---|---|---|
| Règles par mots-clés | 65 / 73 | 0,92 |
| TF-IDF + régression logistique | 56 / 73 | 0,77 |
| LLM | 67 / 73 | 0,92 |

Le modèle TF-IDF est évalué par validation croisée, sur des messages
jamais vus à l'entraînement.

## 3. Lien entre avertissements et arrêts graves

Un arrêt grave est un arrêt forcé d'au moins 1 heure, non décidé par une
personne. Les 30 incidents sont comparés à 5 778 moments normaux.

| Fenêtre | Avertissement avant un incident | Avant un moment normal |
|---|---|---|
| 24 h | 13 % | 5,6 % |
| 48 h | 13 % | 10,3 % |

Les 13 % ne correspondent qu'à 4 incidents : le signal est trop faible
pour conclure.

## Limites

- Il n'y a pas de journal de pannes : les arrêts forcés servent de substitut.
- L'étiquetage a été fait avec l'aide d'une IA, sans expert éolien. Le score
  du LLM est donc peut-être trop favorable.
- Les mots-clés des règles ont été choisis en regardant les messages testés.
- Les données sont peu nombreuses : 73 messages et 30 incidents.

## Suites possibles

- Ajouter les années 2019 à 2022
- Utiliser les mesures des capteurs, comme les températures
- Faire vérifier les familles par un technicien éolien

## Organisation

```
notebooks/
  01_exploration.ipynb
  02_nettoyage.ipynb
  03_classification.ipynb
  04_lien_pannes.ipynb
data/
  etiquettes.csv
power_bi/
  tableau_de_bord_alarmes.pbix
  tableau_de_bord.png
```

## Source et licence des données

Kelmarsh wind farm data, Cubico, licence CC BY 4.0,
https://doi.org/10.5281/zenodo.16807551.
Les données ont été filtrées, nettoyées et étiquetées pour ce projet.

## Auteure

Hanaa, élève ingénieure en informatique (ENSIM Le Mans / ENSIAS Rabat).
