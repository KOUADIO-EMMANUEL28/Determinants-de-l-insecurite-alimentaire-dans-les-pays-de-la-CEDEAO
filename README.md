# Determinants-de-l-insecurite-alimentaire-dans-les-pays-de-la-CEDEAO
Analyse économétrique des déterminants de l'insécurité alimentaire dans les pays de la CEDEAO sur la période 2011–2025. Ce projet mobilise des données de panel, RStudio et des modèles économétriques (MCO , effets fixes et effets aléatoires) afin d'identifier les principaux facteurs associés à l'insécurité alimentaire.

# Description

Ce projet présente une analyse économétrique des déterminants de l'insécurité alimentaire dans les quinze pays de la Communauté Économique des États de l'Afrique de l'Ouest (CEDEAO) à l'aide de modèles de données de panel.

L'objectif est d'identifier les principaux facteurs économiques et agricoles susceptibles d'influencer la prévalence de la sous-alimentation en mobilisant des données issues de la Banque mondiale et de la FAOSTAT.

L'étude couvre une période de quinze années et repose sur un panel équilibré de 225 observations (15 pays × 15 années). Les données ont été préparées sous SQL et analysées sous RStudio en suivant une démarche économétrique complète comprenant :

- la collecte et la préparation des données ;
- l'analyse exploratoire ;
- l'analyse de corrélation ;
- le test de multicolinéarité ;
- l'estimation des modèles Pooling MCO, Effets Fixes et Effets Aléatoires ;
- la sélection du modèle optimal à l'aide des tests économétriques ;
- l'interprétation des résultats.

# Sources des données


Les données utilisées dans ce projet proviennent de deux bases de données internationales reconnues pour la qualité et la fiabilité de leurs statistiques :

- **Banque mondiale (World Development Indicators - WDI)** : principaux indicateurs macroéconomiques, démographiques et d'infrastructures.
- **FAOSTAT (Organisation des Nations Unies pour l'alimentation et l'agriculture - FAO)** : indicateurs relatifs à la sécurité alimentaire.

Les données ont été téléchargées sous forme de séries temporelles annuelles, puis fusionnées à l'aide des variables **Pays** et **Année** afin de constituer un panel équilibré couvrant les quinze pays de la CEDEAO.

## Variables utilisées

| Variable | Description | Source |
|----------|-------------|--------|
| Insecur | Prévalence de la sous-alimentation (% de la population) | FAOSTAT |
| IPC | Inflation, prix à la consommation (variation annuelle en %) | Banque mondiale |
| PIBhbt | PIB par habitant (US$ constants) | Banque mondiale |
| AgriV | Valeur ajoutée agricole (% du PIB) | Banque mondiale |
| Com | Commerce (% du PIB) | Banque mondiale |
| Elec | Accès à l'électricité (% de la population) | Banque mondiale |
| Popru | Population rurale (% de la population totale) | Banque mondiale |
| TerA | Terres agricoles (% de la superficie totale) | Banque mondiale |

## Couverture de l'étude

- **Zone géographique :** Communauté Économique des États de l'Afrique de l'Ouest (CEDEAO).
- **Nombre de pays :** 15.
- **Période d'étude :** 2011 – 2025.
- **Nombre total d'observations :** 225.
- **Structure des données :** Panel équilibré (Balanced Panel).

## Liens vers les bases de données

- Banque mondiale : https://data.worldbank.org/
- FAOSTAT : https://www.fao.org/faostat/

  # Outils

Les analyses ont été réalisées à l'aide des outils suivants :

| Outil | Utilisation |
|--------|-------------|
| **SQL (MySQL)** | Création de la base de données, importation des fichiers, structuration des tables, nettoyage des données, contrôle de la qualité des données, gestion des valeurs manquantes, fusion des tables et préparation du jeu de données final. |
| **R** | Estimation des modèles économétriques, analyses statistiques et visualisation des résultats. |
| **RStudio** | Environnement de développement pour la programmation en R et l'exécution de l'ensemble du workflow analytique. |

## Principales bibliothèques R utilisées

| Package | Rôle |
|---------|------|
| **readxl** | Importation des données Excel dans R. |
| **dplyr** | Manipulation, filtrage et transformation des données. |
| **psych** | Calcul des statistiques descriptives. |
| **corrplot** | Visualisation de la matrice de corrélation. |
| **ggplot2** | Création des graphiques et visualisations. |
| **car** | Diagnostic de la multicolinéarité (Variance Inflation Factor - VIF). |
| **plm** | Estimation des modèles de données de panel (MCO , effets fixes et effets aléatoires). |
| **lmtest** | Réalisation des tests économétriques (F de Fisher, Breusch-Pagan, Breusch-Godfrey, Hausman, etc.). |
| **sandwich** | Calcul des erreurs standards robustes pour les modèles de panel. |

# Préparation des données

Avant l'analyse économétrique, les données ont été soumises à plusieurs étapes de préparation afin de garantir leur cohérence, leur qualité et leur compatibilité avec les modèles de données de panel.

## 1. Création de la base de données

Les différents jeux de données téléchargés depuis la Banque mondiale et la FAOSTAT ont été importés dans une base de données relationnelle SQL.

Chaque indicateur a été stocké dans une table distincte afin de faciliter leur gestion et leur mise à jour.

## 2. Nettoyage des données

Plusieurs opérations de nettoyage ont été réalisées :

- vérification des types de données ;
- suppression des doublons éventuels ;
- harmonisation des noms des pays ;
- uniformisation du format des années ;
- contrôle des incohérences et des valeurs aberrantes.

## 3. Fusion des données

Les différentes tables ont ensuite été fusionnées à l'aide des variables **Pays** et **Année** afin d'obtenir une base unique regroupant l'ensemble des indicateurs retenus pour l'étude.

## 4. Traitement des valeurs manquantes

Certaines variables présentaient des observations manquantes.

Afin de conserver un panel équilibré sur l'ensemble de la période d'étude (2011–2025), les valeurs manquantes ont été traitées selon des méthodes simples adaptées à la nature des séries :

- remplacement par la moyenne lorsque les valeurs manquantes étaient isolées ;
- approximation entre les observations voisines lorsque cela était pertinent ;
- report de la dernière observation disponible (Last Observation Carried Forward) pour les variables évoluant lentement.

Ces traitements ont permis de limiter la perte d'observations tout en conservant la structure du panel.

## 5. Construction du panel

Après nettoyage et fusion, la base finale présente les caractéristiques suivantes :

- **15 pays de la CEDEAO** ;
- **15 années d'observation (2011–2025)** ;
- **225 observations** ;
- **Panel équilibré**.

Cette base constitue le jeu de données utilisé pour l'ensemble des analyses économétriques réalisées sous R.


# Analyse exploratoire des données (il fait l'objet d'un autre repository special)

L'analyse exploratoire des données (Exploratory Data Analysis - EDA) a été réalisée afin de mieux comprendre la structure des données, d'identifier les tendances générales et de détecter d'éventuelles anomalies avant l'estimation des modèles économétriques.

Les analyses suivantes ont été effectuées :

## 1. Statistiques descriptives

Des statistiques descriptives ont été calculées pour l'ensemble des variables de l'étude, notamment :

- la moyenne ;
- la médiane ;
- l'écart-type ;
- les valeurs minimales et maximales ;
- les quartiles.

Cette étape a permis d'apprécier la dispersion des données ainsi que les différences entre les pays de la CEDEAO.

---

## 2. Analyse de la distribution des variables

La distribution de chaque variable a été examinée à l'aide de graphiques afin d'identifier :

- les asymétries ;
- les valeurs extrêmes (outliers) ;
- les différences de dispersion entre les indicateurs.

Des histogrammes et des boîtes à moustaches (boxplots) ont été utilisés pour cette analyse.

---

## 3. Analyse de corrélation

Une matrice de corrélation de Pearson a été calculée afin d'étudier les relations linéaires entre les variables explicatives.

Cette étape permet notamment :

- d'identifier les variables fortement corrélées ;
- de détecter un éventuel risque de multicolinéarité ;
- de mieux comprendre les relations entre les indicateurs économiques et agricoles.

Les résultats ont été représentés graphiquement à l'aide d'une matrice de corrélation.

---

## 4. Vérification de la multicolinéarité

Avant l'estimation des modèles de données de panel, la présence d'une éventuelle multicolinéarité a été évaluée à l'aide du **Variance Inflation Factor (VIF)**.

Les résultats obtenus montrent que l'ensemble des variables présentent un **VIF inférieur à 5**, indiquant l'absence de multicolinéarité préoccupante entre les variables explicatives.

Cette condition permet d'estimer les modèles économétriques dans des conditions satisfaisantes.

# Analyse économétrique

L'objectif de cette analyse est d'identifier les principaux déterminants de l'insécurité alimentaire dans les pays de la CEDEAO à partir d'un modèle de données de panel.

Compte tenu de la structure longitudinale des données (15 pays observés sur une période de 15 années), trois modèles économétriques ont été estimés successivement afin d'identifier la spécification la plus adaptée.

## 1. Modèle poolé (MCO)

Le modèle poolé (Moindres Carrés Ordinaires) considère que les observations sont homogènes et ne tient pas compte des spécificités propres à chaque pays.

Le modèle estimé est le suivant :

\[
Insecur_{it}= \beta_0+\beta_1IPC_{it}+\beta_2PIBhbt_{it}+\beta_3AgriV_{it}+\beta_4Com_{it}+\beta_5Elec_{it}+\beta_6Popru_{it}+\beta_7TerA_{it}+\varepsilon_{it}
\]

où :

- \(Insecur\) représente la prévalence de la sous-alimentation ;
- \(IPC\) : Inflation ;
- \(PIBhbt\) : PIB par habitant ;
- \(AgriV\) : Valeur ajoutée agricole ;
- \(Com\) : Commerce (% du PIB) ;
- \(Elec\) : Accès à l'électricité ;
- \(Popru\) : Population rurale ;
- \(TerA\) : Terres agricoles.

---

## 2. Modèle à effets fixes

Le modèle à effets fixes permet de prendre en compte les caractéristiques propres à chaque pays qui demeurent constantes dans le temps (géographie, institutions, climat, etc.).

Il est particulièrement adapté lorsque ces effets individuels sont susceptibles d'être corrélés avec les variables explicatives.

---

## 3. Modèle à effets aléatoires

Le modèle à effets aléatoires suppose que les différences entre les pays sont aléatoires et ne sont pas corrélées avec les variables explicatives.

Cette hypothèse permet d'obtenir des estimations plus efficaces lorsque les conditions du modèle sont satisfaites.

---

## 4. Sélection du modèle

Afin d'identifier le modèle le plus approprié, trois tests économétriques ont été réalisés :

- **Test F de Fisher** : comparaison entre le modèle MCO et le modèle à effets fixes ;
- **Test LM de Breusch-Pagan** : comparaison entre le modèle MCO et le modèle à effets aléatoires ;
- **Test de Hausman** : comparaison entre les modèles à effets fixes et à effets aléatoires.

Les résultats de ces tests permettent de sélectionner le modèle offrant la meilleure représentation des données.


# Résultats

Trois modèles de données de panel ont été estimés afin d'analyser les déterminants de l'insécurité alimentaire dans les pays de la CEDEAO : le modèle poolé (MCO), le modèle à effets fixes et le modèle à effets aléatoires.

## 1. Modèle poolé (MCO)

Le modèle poolé constitue la première estimation réalisée. Il suppose que les observations sont homogènes et ne tient pas compte des spécificités propres à chaque pays.

Les principaux résultats sont les suivants :

| Indicateur | Valeur |
|------------|-------:|
| Nombre d'observations | 225 |
| Nombre de pays | 15 |
| Nombre d'années | 15 |
| R² | 0,676 |
| R² ajusté | 0,665 |
| Statistique F | 64,60 |
| p-value | < 0,001 |

Le coefficient de détermination (R² = 0,676) indique que le modèle explique environ **67,6 %** de la variation de l'insécurité alimentaire. Le test global de Fisher est hautement significatif (p < 0,001), ce qui montre que les variables explicatives prises dans leur ensemble contribuent significativement à expliquer la variable dépendante.

---

## 2. Modèle à effets fixes

Le modèle à effets fixes prend en compte les caractéristiques propres à chaque pays qui demeurent constantes au cours du temps.

Les principaux résultats sont présentés ci-dessous.

| Variable | Coefficient | p-value |
|----------|------------:|---------:|
| IPC | 0,057 | 0,067 |
| PIB par habitant | -0,007 | 0,033 |
| Valeur ajoutée agricole | -0,019 | 0,865 |
| Commerce | -0,029 | 0,523 |
| Accès à l'électricité | -0,133 | 0,061 |
| Population rurale | -0,579 | 0,042 |
| Terres agricoles | -0,021 | 0,886 |

Au seuil de significativité de 5 %, le **PIB par habitant** et la **population rurale** exercent un effet statistiquement significatif sur l'insécurité alimentaire.

L'**accès à l'électricité** et l'**inflation** apparaissent significatifs uniquement au seuil de 10 %.

En revanche, la valeur ajoutée agricole, le commerce et les terres agricoles ne présentent pas d'effet statistiquement significatif dans le modèle estimé.

---

## 3. Modèle à effets aléatoires

Le modèle à effets aléatoires a également été estimé afin de comparer ses performances à celles du modèle à effets fixes.

Les principaux indicateurs obtenus sont les suivants :

| Indicateur | Valeur |
|------------|-------:|
| R² | 0,229 |
| Chi² | 64,31 |
| p-value | < 0,001 |

Les coefficients estimés montrent des résultats globalement cohérents avec ceux du modèle à effets fixes, bien que certaines différences apparaissent en termes de significativité statistique.

---

## 4. Sélection du modèle

Le choix du modèle final repose sur trois tests économétriques.

### Test F de Fisher

| Résultat | Valeur |
|----------|--------|
| F | 33,161 |
| p-value | < 0,001 |

Le test rejette l'hypothèse d'absence d'effets individuels. Le modèle à effets fixes est donc préféré au modèle poolé.

---

### Test LM de Breusch-Pagan

| Résultat | Valeur |
|----------|--------|
| χ² | 459,01 |
| p-value | < 0,001 |

Le test indique que le modèle à effets aléatoires est préférable au modèle poolé.

---

### Test de Hausman

| Résultat | Valeur |
|----------|--------|
| χ² | 26,413 |
| p-value | 0,000425 |

Le test de Hausman rejette l'hypothèse nulle d'absence de corrélation entre les effets individuels et les variables explicatives.

Par conséquent, **le modèle à effets fixes est retenu comme modèle final**, car il fournit des estimations cohérentes et adaptées à la structure des données.

# Interprétation des résultats

À l'issue des tests de sélection (test F de Fisher, test LM de Breusch-Pagan et test de Hausman), le **modèle à effets fixes** a été retenu comme la spécification la plus appropriée pour analyser les déterminants de l'insécurité alimentaire dans les pays de la CEDEAO. Les interprétations ci-dessous reposent sur les coefficients estimés de ce modèle.

## Inflation (IPC)

Le coefficient associé à l'inflation est **positif** (β = 0,057) et significatif au seuil de **10 %** (p = 0,067).

Toutes choses égales par ailleurs, **une augmentation d'un point de pourcentage du taux d'inflation est associée à une hausse moyenne de 0,057 point de pourcentage de la prévalence de la sous-alimentation**.

Ce résultat suggère qu'une hausse du niveau général des prix réduit le pouvoir d'achat des ménages et limite leur accès à une alimentation suffisante, en particulier pour les populations les plus vulnérables.

---

## PIB par habitant

Le coefficient du PIB par habitant est **négatif** (β = -0,007) et significatif au seuil de **5 %** (p = 0,033).

Toutes choses égales par ailleurs, **une augmentation d'une unité du PIB par habitant (selon l'unité monétaire de la base de données) est associée à une diminution moyenne de 0,007 point de pourcentage de la prévalence de la sous-alimentation**.

Ce résultat indique qu'une amélioration du niveau de vie favorise un meilleur accès des ménages aux ressources alimentaires.

---

## Valeur ajoutée agricole

Le coefficient estimé est **négatif** (β = -0,019), mais n'est pas statistiquement significatif (p = 0,865).

Toutes choses égales par ailleurs, **une augmentation d'un point de pourcentage de la valeur ajoutée agricole est associée à une baisse moyenne de 0,019 point de pourcentage de la prévalence de la sous-alimentation**.

Toutefois, cette relation n'étant pas significative, aucun effet statistiquement établi ne peut être conclu.

---

## Commerce

Le coefficient associé au commerce est **négatif** (β = -0,029), mais non significatif (p = 0,523).

Toutes choses égales par ailleurs, **une augmentation d'un point de pourcentage du commerce (en pourcentage du PIB) est associée à une diminution moyenne de 0,029 point de pourcentage de la prévalence de la sous-alimentation**.

Cependant, cet effet n'est pas statistiquement significatif dans le modèle estimé.

---

## Accès à l'électricité

Le coefficient de l'accès à l'électricité est **négatif** (β = -0,133) et significatif au seuil de **10 %** (p = 0,061).

Toutes choses égales par ailleurs, **une augmentation d'un point de pourcentage de la population ayant accès à l'électricité est associée à une diminution moyenne de 0,133 point de pourcentage de la prévalence de la sous-alimentation**.

Ce résultat souligne le rôle des infrastructures dans l'amélioration des conditions de vie, notamment à travers une meilleure conservation des denrées alimentaires, le développement des activités économiques et l'amélioration des chaînes d'approvisionnement.

---

## Population rurale

Le coefficient associé à la population rurale est **négatif** (β = -0,579) et significatif au seuil de **5 %** (p = 0,042).

Toutes choses égales par ailleurs, **une augmentation d'un point de pourcentage de la population rurale est associée à une diminution moyenne de 0,579 point de pourcentage de la prévalence de la sous-alimentation**.

Ce résultat peut s'expliquer par le fait qu'une part importante des populations rurales participe directement aux activités agricoles, favorisant ainsi la disponibilité alimentaire locale. Cette interprétation doit toutefois être considérée avec prudence et replacée dans le contexte socio-économique propre aux pays étudiés.

---

## Terres agricoles

Le coefficient estimé est **négatif** (β = -0,021), mais n'est pas statistiquement significatif (p = 0,886).

Toutes choses égales par ailleurs, **une augmentation d'un point de pourcentage de la superficie des terres agricoles est associée à une diminution moyenne de 0,021 point de pourcentage de la prévalence de la sous-alimentation**.

Néanmoins, cette relation n'étant pas statistiquement significative, aucune conclusion robuste ne peut être tirée quant à son influence sur l'insécurité alimentaire.

---

## Synthèse

Les résultats montrent que plusieurs variables économiques et structurelles sont associées à l'évolution de l'insécurité alimentaire dans les pays de la CEDEAO.

Parmi les variables étudiées :

- une **hausse de l'inflation** est associée à une augmentation de l'insécurité alimentaire ;
- une **augmentation du PIB par habitant** est associée à une diminution de l'insécurité alimentaire ;



# Recommandations

Les résultats de cette analyse mettent en évidence plusieurs facteurs susceptibles d'influencer l'évolution de l'insécurité alimentaire dans les pays de la CEDEAO. À partir des estimations obtenues, les recommandations suivantes peuvent être formulées.

## 1. Renforcer les politiques de stabilité des prix

L'inflation étant associée à une augmentation de l'insécurité alimentaire, les autorités publiques devraient mettre en œuvre des politiques visant à limiter les fortes hausses des prix, notamment ceux des produits alimentaires de première nécessité.

Parmi les mesures envisageables figurent :

- le renforcement des stocks alimentaires stratégiques ;
- le soutien aux filières agricoles locales ;
- le contrôle des tensions inflationnistes affectant les produits essentiels.

---

## 2. Favoriser une croissance économique inclusive

Le PIB par habitant présente une relation négative avec l'insécurité alimentaire.

Les politiques économiques devraient ainsi favoriser une croissance créatrice d'emplois et une amélioration durable des revenus des ménages afin de renforcer leur capacité d'accès à une alimentation suffisante et équilibrée.

---

## 3. Améliorer l'accès aux infrastructures énergétiques

L'accès à l'électricité apparaît comme un facteur associé à une diminution de l'insécurité alimentaire.

Le développement des infrastructures électriques, notamment dans les zones rurales, pourrait contribuer à :

- améliorer la conservation des denrées alimentaires ;
- soutenir les activités de transformation agricole ;
- favoriser le développement économique local.

---

## 4. Soutenir le développement des zones rurales

La population rurale présente une association négative avec l'insécurité alimentaire dans le modèle estimé.

Les politiques publiques pourraient renforcer :

- les investissements dans les infrastructures rurales ;
- l'accès au crédit agricole ;
- la mécanisation des exploitations ;
- les services de vulgarisation agricole.

Ces actions contribueraient à améliorer la productivité agricole et les conditions de vie des populations rurales.

---

## 5. Renforcer les systèmes d'information statistique

Certaines variables de l'étude comportaient des valeurs manquantes nécessitant un traitement préalable.

L'amélioration de la qualité, de la disponibilité et de la régularité des statistiques nationales permettrait de produire des analyses économétriques plus robustes et de faciliter le suivi des politiques publiques en matière de sécurité alimentaire.

---

## Perspectives

Ce projet constitue une démonstration complète d'un workflow d'analyse de données de panel sous R appliqué à l'étude de l'insécurité alimentaire dans les pays de la CEDEAO.

Des travaux futurs pourraient approfondir cette analyse en :

- intégrant davantage de variables socio-économiques et climatiques ;
- utilisant des méthodes avancées de traitement des valeurs manquantes ;
- comparant plusieurs spécifications économétriques (modèles dynamiques, GMM, effets temporels, etc.) ;
- élargissant l'étude à d'autres régions d'Afrique.
- un **meilleur accès à l'électricité** est associé à une réduction de l'insécurité alimentaire ;
- une **plus forte proportion de population rurale** est également associée à une diminution de la sous-alimentation dans l'échantillon étudié.

En revanche, la **valeur ajoutée agricole**, le **commerce** et les **terres agricoles** ne présentent pas d'effet statistiquement significatif dans le cadre de cette analyse.


En revanche, la **valeur ajoutée agricole**, le **commerce** et les **terres agricoles** ne présentent pas d'effet statistiquement significatif dans le cadre de cette analyse.
