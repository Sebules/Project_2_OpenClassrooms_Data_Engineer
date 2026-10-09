# 🎓 Projet 2 – Analyse des données de systèmes éducatifs

<a name="francais"></a>
🇫🇷 **Français** · [🇬🇧 English](#english)

> Analyse exploratoire des données éducatives de la Banque mondiale pour identifier les pays à fort potentiel pour l'expansion internationale d'**academy**, une start-up EdTech.

---

## 📌 Contexte

Vous êtes Data Scientist dans **academy**, une start-up de la EdTech qui propose des contenus de formation en ligne pour un public de **niveau lycée et université**. Votre manager, Mark, prépare l'**expansion à l'international** de l'entreprise et vous confie une première mission d'analyse exploratoire :

> Les données de la Banque mondiale sur l'éducation permettent-elles d'informer le choix des pays où s'implanter ? Quels pays présentent aujourd'hui un fort potentiel de clients, et comment ce potentiel va-t-il évoluer ?

Ce projet s'inscrit dans une formation OpenClassrooms.

## 🎯 Objectifs

- Explorer et comprendre la structure des 5 jeux de données **EdStats** de la Banque mondiale.
- Nettoyer les données (faux pays, doublons, valeurs manquantes, casse des codes).
- Réduire le périmètre avec une **approche métier** (topics liés au lycée et à l'université) puis une **approche data** (couverture des données, corrélations).
- Sélectionner un petit nombre d'**indicateurs pertinents et non redondants**.
- Proposer un **classement de pays** à fort potentiel pour academy.

## 📂 Données

Source : [World Bank – Education Statistics (EdStats)](https://datacatalog.worldbank.org/dataset/education-statistics)

| Fichier | Contenu | Utilité dans l'analyse |
|---|---|---|
| `EdStatsData.csv` | Valeur de chaque indicateur par pays et par année (1970–2100) | **Table centrale** (≈ 887 000 lignes) |
| `EdStatsSeries.csv` | Définition et *topic* de chaque indicateur | Filtrage sur les thématiques éducatives |
| `EdStatsCountry.csv` | Métadonnées des pays (région, groupe de revenu, etc.) | Enrichissement et identification des vrais pays |
| `EdStatsFootNote.csv` | Origine/fiabilité des valeurs | Contrôle de la qualité des données |
| `EdStatsCountry-Series.csv` | Notes par pays et par série | Écarté : indicateurs de santé/économie, hors sujet |

> ⚠️ Les fichiers CSV ne sont pas inclus dans le dépôt. Téléchargez-les depuis le lien ci-dessus ou via ce [lien direct](https://s3-eu-west-1.amazonaws.com/static.oc-static.com/prod/courses/files/Parcours_data_scientist/Projet+-+Donn%C3%A9es+%C3%A9ducatives/Projet+Python_Dataset_Edstats_csv.zip), puis placez-les dans le dossier du notebook.

## 🔬 Méthodologie

Le notebook `Projet2-Sebastien.ipynb` est organisé en 3 parties.

### Partie 1 – Exploration et premier nettoyage
- Chargement des 5 fichiers et inspection (dimensions, types, colonnes vides, doublons).
- Suppression des colonnes entièrement vides (`Unnamed`).
- Vérification de la cohérence des codes entre fichiers (`Country Code`, `Indicator Code`) et normalisation de la casse.
- **Identification des vrais pays** en comparant les codes avec la norme **ISO 3166-1 alpha-3** : retrait des 26 agrégats régionaux (`WLD`, `ARB`, `EUU`, `LIC`…), conservation du **Kosovo (XKX)** et des **Îles Vierges britanniques (VGB)**.
- Complétion de valeurs manquantes (région, groupe de revenu) pour Gibraltar, Nauru et les Îles Vierges britanniques.

### Partie 2 – Réduction du périmètre
**Approche métier**
- Jointure avec `Series` pour ne garder que les topics éducatifs.
- Exclusion des niveaux sans lien avec le public cible (primaire, pré-primaire, petite enfance, alphabétisation, enseignants, égalité des chances).
- Choix des années pertinentes d'après la densité de données : **1970 à 2010 (pas de 5 ans)** pour l'historique, **2015 à 2030** pour les projections (la colonne 2017 est vide, les projections au-delà de 2030 sont écartées).

**Approche data**
- Calcul de la proportion de valeurs renseignées par année, par topic et par indicateur (heatmaps).
- Réduction des indicateurs *Attainment* (sources Barro-Lee `BAR` et projections `PRJ`) aux niveaux secondaire/tertiaire, populations 15 ans et plus, sexes confondus.
- Tests de normalité (histogrammes, Q-Q plots, **Shapiro-Wilk**) : les distributions ne sont pas normales, donc utilisation de la **corrélation de Spearman** plutôt que Pearson.
- Suppression des indicateurs redondants (corrélation supérieure à 70 %).
- Retrait des pays sans historique ou sans projection : **131 pays** retenus.

### Partie 3 – Indicateurs finaux et classement des pays

**6 indicateurs retenus :**

| Indicateur | Description |
|---|---|
| `BAR.SEC.CMPT.15UP.ZS` | % de la population de 15 ans et plus ayant achevé le secondaire |
| `BAR.TER.CMPT.15UP.ZS` | % de la population de 15 ans et plus ayant achevé le supérieur |
| `SE.SEC.ENRR` | Taux brut de scolarisation dans le secondaire |
| `SE.TER.ENRR` | Taux brut de scolarisation dans le supérieur |
| `PRJ.ATT.15UP.3.MF` | Part projetée de la population de 15 ans et plus ayant atteint le lycée |
| `PRJ.ATT.15UP.4.MF` | Part projetée de la population de 15 ans et plus ayant atteint le post-bac non universitaire |

**Classement :**
1. Statistiques descriptives par indicateur (moyenne, médiane, écart-type, quartiles) et distributions par région.
2. **Top 5 par indicateur** (niveau moyen sur la période).
3. **Top 5 par évolution** (moyenne 2000-2005-2010 moins moyenne 1970-1975-1980).
4. Croisement des deux classements avec un **score** par pays, séparé secondaire / tertiaire.
5. Visualisations : barplots et cartes choroplèthes mondiales.

## 📊 Principaux résultats

- De 1970 à 2010, la part de la population ayant achevé le secondaire est passée en moyenne de **8,8 % à 28,3 %**, et le taux de scolarisation dans le supérieur de **6,8 % à 43,5 %** : l'éducation progresse partout, mais **les écarts entre pays se creusent**.
- Les distributions sont asymétriques à droite : quelques pays très éduqués (surtout en Europe) tirent la moyenne, tandis que l'Afrique concentre les valeurs les plus faibles.
- Les projections de la Banque mondiale (2015–2030) annoncent une progression modeste, ce qui contraste avec la dynamique historique.
- Le classement final fait ressortir, par score combiné : **Australie** (en tête), puis **Canada, République tchèque, Finlande, Ukraine et Corée du Sud**.
- Une restriction aux seuls pays à état civil complet (`Vital registration complete`) ramènerait l'échantillon de 131 à 67 pays ; elle n'a pas été retenue afin d'éviter un biais de sélection.

**Conclusion : ces données permettent d'orienter une première sélection de marchés, mais elles ne suffisent pas seules (pas d'information sur la demande en ligne, l'accès à Internet, le pouvoir d'achat ou la concurrence).**

## 🛠️ Outils et bibliothèques

- **Python 3**, **Jupyter Notebook**
- `pandas`, `numpy` : manipulation des données
- `matplotlib`, `seaborn` : visualisations statistiques
- `scipy.stats` : tests de normalité et corrélations
- `plotly` : cartes choroplèthes interactives
- `geopandas`, `chart_studio` : importés dans le notebook

## 🚀 Lancer le projet

```bash
# 1. Cloner le dépôt
git clone <url-du-depot>
cd <nom-du-depot>

# 2. Installer les dépendances
pip install -r requirements.txt

# 3. Placer les 5 fichiers EdStats*.csv dans le dossier du notebook

# 4. Lancer le notebook
jupyter notebook Projet2-Sebastien.ipynb
```

> ℹ️ Le notebook charge les fichiers depuis le répertoire courant (`Path(os.getcwd())`) et télécharge la liste des codes ISO depuis GitHub : une connexion Internet est nécessaire à l'exécution.

## 📁 Structure du dépôt

```
.
├── Projet2-Sebastien.ipynb   # Notebook d'analyse complet
├── README.md                 # Ce fichier
└── EdStats*.csv              # Données de la Banque mondiale (à télécharger)
```

## ⚠️ Limites et pistes d'amélioration

- Forte proportion de valeurs manquantes avant 2010 pour de nombreux indicateurs.
- Les indicateurs Barro-Lee s'arrêtent en 2010, les projections commencent en 2015 : pas de données récentes observées.
- Le classement repose sur un score de présence dans les tops, sans pondération entre indicateurs.
- Pistes : croiser avec des données économiques (PIB par habitant, démographie) et numériques (accès Internet), pondérer les indicateurs, tenir compte de la taille de la population cible.


---

<a name="english"></a>
# 🎓 Project 2 – Analysis of Education Systems Data

[🇫🇷 Français](#francais) · 🇬🇧 **English**

> Exploratory analysis of World Bank education data to identify high-potential countries for the international expansion of **academy**, an EdTech start-up.

---

## 📌 Context

You are a Data Scientist at **academy**, an EdTech start-up offering online training content for **high school and university students**. Your manager, Mark, is preparing the company's **international expansion** and gives you a first exploratory analysis mission:

> Can World Bank education data help decide which countries to enter? Which countries show high customer potential today, and how will that potential evolve?

This project is part of an OpenClassrooms training programme.

## 🎯 Objectives

- Explore and understand the structure of the 5 World Bank **EdStats** datasets.
- Clean the data (invalid countries, duplicates, missing values, code casing).
- Narrow the scope with a **business approach** (high school and university topics) and then a **data approach** (data coverage, correlations).
- Select a small number of **relevant, non-redundant indicators**.
- Propose a **ranking of high-potential countries** for academy.

## 📂 Data

Source: [World Bank – Education Statistics (EdStats)](https://datacatalog.worldbank.org/dataset/education-statistics)

| File | Content | Use in the analysis |
|---|---|---|
| `EdStatsData.csv` | Value of each indicator by country and year (1970–2100) | **Core table** (≈ 887,000 rows) |
| `EdStatsSeries.csv` | Definition and *topic* of each indicator | Filtering on education topics |
| `EdStatsCountry.csv` | Country metadata (region, income group, etc.) | Enrichment and identification of real countries |
| `EdStatsFootNote.csv` | Origin/reliability of values | Data quality check |
| `EdStatsCountry-Series.csv` | Notes by country and series | Discarded: health/economic indicators, out of scope |

> ⚠️ The CSV files are not included in the repository. Download them from the link above or via this [direct link](https://s3-eu-west-1.amazonaws.com/static.oc-static.com/prod/courses/files/Parcours_data_scientist/Projet+-+Donn%C3%A9es+%C3%A9ducatives/Projet+Python_Dataset_Edstats_csv.zip), then place them in the notebook folder.

## 🔬 Methodology

The notebook `Projet2-Sebastien.ipynb` is organised in 3 parts.

### Part 1 – Exploration and first cleaning
- Loading and inspecting the 5 files (dimensions, types, empty columns, duplicates).
- Removing fully empty columns (`Unnamed`).
- Checking consistency of codes across files (`Country Code`, `Indicator Code`) and normalising casing.
- **Identifying real countries** by comparing codes with the **ISO 3166-1 alpha-3** standard: removal of 26 regional aggregates (`WLD`, `ARB`, `EUU`, `LIC`…), keeping **Kosovo (XKX)** and the **British Virgin Islands (VGB)**.
- Filling missing values (region, income group) for Gibraltar, Nauru and the British Virgin Islands.

### Part 2 – Scope reduction
**Business approach**
- Join with `Series` to keep only education-related topics.
- Excluding levels unrelated to the target audience (primary, pre-primary, early childhood, literacy, teachers, education equality).
- Choosing relevant years based on data density: **1970 to 2010 (5-year steps)** for history, **2015 to 2030** for projections (the 2017 column is empty; projections beyond 2030 are discarded).

**Data approach**
- Computing the share of filled values by year, topic and indicator (heatmaps).
- Narrowing *Attainment* indicators (Barro-Lee `BAR` sources and `PRJ` projections) to secondary/tertiary levels, population aged 15+, both sexes.
- Normality tests (histograms, Q-Q plots, **Shapiro-Wilk**): distributions are not normal, so **Spearman correlation** is used instead of Pearson.
- Removing redundant indicators (correlation above 70%).
- Dropping countries with no history or no projection: **131 countries** kept.

### Part 3 – Final indicators and country ranking

**6 selected indicators:**

| Indicator | Description |
|---|---|
| `BAR.SEC.CMPT.15UP.ZS` | % of population aged 15+ that completed secondary education |
| `BAR.TER.CMPT.15UP.ZS` | % of population aged 15+ that completed tertiary education |
| `SE.SEC.ENRR` | Gross enrolment ratio, secondary |
| `SE.TER.ENRR` | Gross enrolment ratio, tertiary |
| `PRJ.ATT.15UP.3.MF` | Projected share of population aged 15+ that reached upper secondary |
| `PRJ.ATT.15UP.4.MF` | Projected share of population aged 15+ that reached post-secondary non-tertiary |

**Ranking:**
1. Descriptive statistics per indicator (mean, median, standard deviation, quartiles) and distributions by region.
2. **Top 5 by indicator** (average level over the period).
3. **Top 5 by evolution** (mean of 2000-2005-2010 minus mean of 1970-1975-1980).
4. Crossing both rankings with a **score** per country, split between secondary and tertiary.
5. Visualisations: bar plots and world choropleth maps.

## 📊 Key findings

- From 1970 to 2010, the share of the population that completed secondary education rose on average from **8.8% to 28.3%**, and the tertiary gross enrolment ratio from **6.8% to 43.5%**: education is progressing everywhere, but **gaps between countries are widening**.
- Distributions are right-skewed: a few highly educated countries (mostly in Europe) pull the average up, while Africa concentrates the lowest values.
- World Bank projections (2015–2030) forecast only modest progress, in contrast with the historical trend.
- The final combined-score ranking highlights **Australia** (first), followed by **Canada, Czech Republic, Finland, Ukraine and South Korea**.
- Restricting the sample to countries with complete vital registration (`Vital registration complete`) would reduce it from 131 to 67 countries; this was not applied to avoid selection bias.

**Conclusion: this data can guide a first selection of markets, but it is not enough on its own (no information on online demand, Internet access, purchasing power or competition).**

## 🛠️ Tools and libraries

- **Python 3**, **Jupyter Notebook**
- `pandas`, `numpy`: data manipulation
- `matplotlib`, `seaborn`: statistical visualisation
- `scipy.stats`: normality tests and correlations
- `plotly`: interactive choropleth maps
- `geopandas`, `chart_studio`: imported in the notebook

## 🚀 Run the project

```bash
# 1. Clone the repository
git clone <repository-url>
cd <repository-name>

# 2. Install dependencies
pip install -r requirements.txt

# 3. Place the 5 EdStats*.csv files in the notebook folder

# 4. Launch the notebook
jupyter notebook Projet2-Sebastien.ipynb
```

> ℹ️ The notebook loads files from the current directory (`Path(os.getcwd())`) and downloads the ISO country code list from GitHub: an Internet connection is required.

## 📁 Repository structure

```
.
├── Projet2-Sebastien.ipynb   # Full analysis notebook
├── README.md                 # This file
└── EdStats*.csv              # World Bank data (to be downloaded)
```

## ⚠️ Limitations and improvements

- High share of missing values before 2010 for many indicators.
- Barro-Lee indicators stop in 2010 and projections start in 2015: no recent observed data.
- The ranking relies on a presence-in-top score, without weighting between indicators.
- Next steps: cross with economic data (GDP per capita, demographics) and digital data (Internet access), weight indicators, account for the size of the target population.
