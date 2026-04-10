# Analyse de l'Efficacité des Campagnes Marketing

## 📋 Vue d'ensemble du projet

Ce projet analyse l'efficacité des campagnes marketing d'une entreprise et identifie les produits les plus achetés par ses clients. Il combine l'analyse exploratoire des données (EDA) en Python, les tests statistiques, la transformation de données dans Power Query et la création de dashboards interactifs dans Power BI.

**Livrables principaux :**
- 📊 Analyse exploratoire complète avec visualisations
- 📈 Tests statistiques validant l'impact des campagnes
- 🔄 Transformation et normalisation des données
- 📉 Modèle de données et relations Power BI
- 🎯 Dashboard interactif pour la performance des campagnes

---

## 🎯 Objectifs

1. **Comprendre les données** : Analyse exploratoire (EDA) pour identifier les types de variables, les anomalies et les patterns
2. **Valider les hypothèses** : Tests statistiques (t-test, ANOVA, Chi²) pour mesurer l'impact réel des campagnes
3. **Préparer les données** : Nettoyage, pivot/unpivot et transformation dans Power Query
4. **Modéliser les relations** : Schéma d'étoile avec clés principales et filtres correctement configurés
5. **Visualiser les résultats** : Dashboard interactif montrant la performance des campagnes et des produits

---

## 📂 Structure du projet

```
project-root/
│
├── README.md                          # Ce fichier
├── requirements.txt                   # Dépendances Python
│
├── data/
│   ├── raw/
│   │   └── marketing_data.csv         # Dataset brut original
│   ├── processed/
│   │   ├── cleaned_data.csv           # Données nettoyées
│   │   ├── customers.csv              # Table clients pivotée
│   │   ├── campaigns.csv              # Table campagnes
│   │   └── products.csv               # Table produits
│   └── metadata/
│       └── data_dictionary.md         # Description des colonnes
│
├── notebooks/
│   ├── 01_EDA.ipynb                  # Analyse exploratoire complète
│   ├── 02_Statistical_Tests.ipynb    # Tests statistiques et hypothèses
│   └── 03_Data_Preparation.ipynb     # Préparation pour Power BI
│
├── scripts/
│   ├── load_data.py                   # Chargement et inspection des données
│   ├── eda_functions.py               # Fonctions réutilisables pour EDA
│   └── statistical_tests.py           # Implémentation des tests
│
├── visualizations/
│   ├── exploratory/                   # Graphiques EDA (PNG/SVG)
│   ├── statistical/                   # Graphiques des tests
│   └── campaign_analysis/             # Analyses par campagne
│
└── powerbi/
    ├── model/
    │   └── marketing_dashboard.pbix   # Fichier Power BI complet
    ├── queries/
    │   └── power_query_steps.md       # Documentation des transformations
    └── measures/
        └── dax_formulas.md            # Formules DAX utilisées
```

---

## 🛠 Technologies utilisées

| Technologie | Utilisation |
|---|---|
| **Python 3.8+** | Analyse exploratoire, tests statistiques |
| **Pandas** | Chargement, nettoyage et transformation des données |
| **NumPy** | Calculs statistiques et matrices |
| **Scipy/Statsmodels** | Tests statistiques (t-test, ANOVA, Chi²) |
| **Matplotlib/Seaborn** | Visualisations exploratoires |
| **Power Query** | Transformation et pivot des données |
| **Power BI** | Modélisation et dashboards interactifs |
| **DAX** | Mesures et calculs Power BI |

---

## 🚀 Guide de démarrage

### Prérequis
- Python 3.8 ou supérieur
- Power BI Desktop (gratuit)
- Jupyter Notebook ou JupyterLab
- Git (optionnel)

### Installation

1. **Cloner ou télécharger le projet**
   ```bash
   git clone <url-du-repo>
   cd project-root
   ```

2. **Créer un environnement virtuel**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Sur Windows: venv\Scripts\activate
   ```

3. **Installer les dépendances**
   ```bash
   pip install -r requirements.txt
   ```

4. **Lancer Jupyter**
   ```bash
   jupyter notebook
   ```

---

## 📊 Étapes du projet

### Étape 1 : Analyse Exploratoire (EDA)
**Fichier : `notebooks/01_EDA.ipynb`**

#### Objectifs
- Charger le dataset et identifier les types de variables
- Calculer les statistiques descriptives (moyenne, médiane, écart-type)
- Détecter les valeurs manquantes, doublons et anomalies
- Visualiser les distributions et relations entre variables

#### Livrables
- 📈 Histogrammes et boxplots des montants de ventes
- 📊 Bar charts du taux d'acceptation par campagne
- 🔍 Rapport sur les anomalies détectées

#### Code d'exécution
```python
import pandas as pd
import numpy as np
from scripts.eda_functions import *

# Charger les données
df = pd.read_csv('data/raw/marketing_data.csv')

# Analyses descriptives
print(df.describe())
print(f"Valeurs manquantes:\n{df.isnull().sum()}")
print(f"Doublons: {df.duplicated().sum()}")

# Visualisations
visualize_distribution(df)
```

---

### Étape 2 : Tests Statistiques
**Fichier : `notebooks/02_Statistical_Tests.ipynb`**

#### Objectifs
- Valider l'impact des campagnes sur les ventes (ANOVA, t-test)
- Analyser les relations entre variables démographiques et comportement d'achat (Chi²)
- Calculer les corrélations entre variables continues
- Interpréter les p-values (seuil α = 0.05)

#### Tests réalisés
| Test | Hypothèse | Variables |
|---|---|---|
| **ANOVA** | Les montants moyens différent entre les campagnes | Montant × Campagne |
| **t-test** | Différence entre deux groupes | Ex: Web vs Store |
| **Chi²** | Relation entre variables catégoriques | Campagne acceptée × Pays |
| **Pearson/Spearman** | Corrélation entre variables | Âge × Montant dépensé |

#### Livrables
- 📋 Tableau de résumé des p-values et conclusions
- 🎯 Identification des facteurs significatifs
- 📌 Recommandations basées sur les résultats

#### Code d'exécution
```python
from scipy import stats
from scripts.statistical_tests import *

# ANOVA : Impact des campagnes sur les ventes
campaign_groups = [group['Amount'].values for name, group in df.groupby('Campaign')]
f_stat, p_value = stats.f_oneway(*campaign_groups)
print(f"ANOVA - F-statistic: {f_stat:.4f}, p-value: {p_value:.4f}")

# Chi² : Relation campagne × pays
contingency_table = pd.crosstab(df['Campaign_Accepted'], df['Country'])
chi2, p_val = stats.chi2_contingency(contingency_table)[:2]
print(f"Chi² - Statistic: {chi2:.4f}, p-value: {p_val:.4f}")
```

---

### Étape 3 : Transformation des données (Power Query)
**Fichier : `notebooks/03_Data_Preparation.ipynb` / `powerbi/queries/power_query_steps.md`**

#### Objectifs
- Dénormaliser les campagnes, produits et plateformes en colonnes uniques
- Nettoyer et renommer les colonnes
- Créer des clés de jointure pour Power BI
- Valider l'intégrité des données

#### Transformations principales

**1. Unpivot des campagnes**
```
Avant : Campaign_1, Campaign_2, Campaign_3 (colonnes séparées)
Après : Campaign_Name, Campaign_Accepted (colonne unique)
```

**2. Unpivot des produits**
```
Avant : Wine, Fruits, Meat, Fish, Gold, Sweets (montants par colonne)
Après : Product_Name, Amount (colonne unique)
```

**3. Unpivot des plateformes d'achat**
```
Avant : Web_Purchase, Store_Purchase, Catalog_Purchase
Après : Purchase_Channel, Amount (colonne unique)
```

**4. Nettoyage**
- Renommer les colonnes : `Cust_ID` → `CustomerID`
- Formater les dates : Conversion en `Date` type
- Supprimer les espaces vides dans les textes

#### Livrables
- 📁 Fichiers CSV transformés prêts pour Power BI
- 📝 Documentation des étapes Power Query
- ✅ Validation des relations et clés primaires

---

### Étape 4 : Modélisation Power BI
**Fichier : `powerbi/model/marketing_dashboard.pbix`**

#### Schéma de données

```
┌─────────────────────┐
│  DIM_Customers      │
├─────────────────────┤
│ CustomerID (PK)     │
│ Age                 │
│ Country             │
│ Income              │
│ Marital_Status      │
│ Education           │
└──────────┬──────────┘
           │
           │ 1:n
           │
┌──────────┴──────────┐
│  FACT_Transactions  │
├─────────────────────┤
│ TransactionID (PK)  │
│ CustomerID (FK)     │
│ Amount              │
│ Date                │
│ Campaign_ID (FK)    │
│ Product_ID (FK)     │
│ Channel_ID (FK)     │
└──────────┬──────────┘
           │
    ┌──────┼──────┬──────┐
    │      │      │      │
    1:n    1:n    1:n    1:n
    │      │      │      │
┌───┴──┐ ┌─┴───┐ ┌─┴───┐
│Camp. │ │Prod.│ │Chan.│
└──────┘ └─────┘ └─────┘
```

#### Relations configurées
- `FACT_Transactions.CustomerID` → `DIM_Customers.CustomerID` (1:n)
- `FACT_Transactions.Campaign_ID` → `DIM_Campaigns.Campaign_ID` (1:n)
- `FACT_Transactions.Product_ID` → `DIM_Products.Product_ID` (1:n)
- `FACT_Transactions.Channel_ID` → `DIM_Channels.Channel_ID` (1:n)

#### Mesures DAX créées
```dax
// Total des ventes
Total Sales = SUM(FACT_Transactions[Amount])

// Nombre de clients uniques
Unique Customers = DISTINCTCOUNT(FACT_Transactions[CustomerID])

// Taux d'acceptation par campagne (%)
Campaign Acceptance Rate = 
    DIVIDE(
        COUNTIF(FACT_Transactions, FACT_Transactions[Campaign_Accepted] = 1),
        DISTINCTCOUNT(FACT_Transactions[CustomerID]),
        0
    ) * 100

// Montant moyen par client
Average Order Value = AVERAGEX(VALUES(FACT_Transactions[CustomerID]), [Total Sales])
```

---

### Étape 5 : Dashboard Power BI
**Fichier : `powerbi/model/marketing_dashboard.pbix`**

#### Visualisations incluses

1. **KPI Cards**
   - Total des ventes (somme)
   - Nombre de clients uniques
   - Montant moyen par commande
   - Taux d'acceptation global (%)

2. **Nombre de clients par campagne**
   - Bar chart horizontal
   - Tri décroissant par effectif

3. **Chiffre d'affaires par campagne**
   - Column chart coloré
   - Comparison avec période précédente (si applicable)

4. **Répartition des ventes par produit et campagne**
   - Stacked bar chart (produits × campagnes)
   - Permet d'identifier les produits phares

5. **Achats par plateforme**
   - Pie chart ou donut chart
   - Pourcentages et montants absolus
   - Canaux : Web, Store, Catalogue

6. **Analyse par démographie**
   - Ventes par pays (map ou bar chart)
   - Distribution par groupe d'âge
   - Impact du statut matrimonial/éducation

#### Filtres et Slicers
- **Slicer Campagne** : Filtrer par campagne unique ou multiple
- **Slicer Produit** : Afficher les résultats par produit
- **Slicer Pays** : Segmenter par géographie
- **Slicer Période** : Range de dates si colonne `Date` présente

#### Design et convivialité
- 📐 Thème cohérent avec couleurs corporate
- ♿ Haute lisibilité (police sans-serif, contraste suffisant)
- 📱 Responsive : adaptable tablette/mobile
- 🎯 Navigation intuitive avec boutons/bookmarks
- 💡 Légendes claires et étiquettes explicites

---

## 📈 Résultats attendus

### Insights clés à découvrir
- ✅ Quelle(s) campagne(s) génère(nt) le plus de ventes ?
- ✅ Quel produit est le plus acheté globalement ?
- ✅ Quelle démographie répond le mieux aux campagnes ?
- ✅ Quel canal d'achat (Web/Store/Catalogue) est dominant ?
- ✅ Y a-t-il une saisonnalité ou tendance temporelle ?

### Recommandations typiques
1. 🎯 Augmenter l'investissement dans les campagnes performantes
2. 💰 Promouvoir les produits complémentaires à ceux déjà achetés
3. 📍 Cibler géographiquement les régions à fort potentiel
4. 👥 Adapter le message marketing par groupe démographique
5. 🛒 Optimiser le canal d'achat préféré des clients

---

## 🔧 Troubleshooting

### Problème : Erreur de chargement des données
```python
# Vérifier l'encodage du fichier CSV
df = pd.read_csv('data/raw/marketing_data.csv', encoding='utf-8')
# Ou essayer latin-1 si utf-8 ne fonctionne pas
df = pd.read_csv('data/raw/marketing_data.csv', encoding='latin-1')
```

### Problème : Colonnes mal formatées dans Power BI
- ✓ Vérifier les types de données dans Power Query
- ✓ Utiliser "Détecter le type de données" pour les colonnes numériques
- ✓ Formater les montants en devise appropriée

### Problème : Filtres ne fonctionnent pas
- ✓ Vérifier que les relations sont correctement configurées (1:n)
- ✓ Vérifier la direction des filtres (doit être correct automatiquement)
- ✓ S'assurer que les clés étrangères n'ont pas de valeurs NULL

---

## 📚 Ressources supplémentaires

### Statistiques
- [Scipy Stats Documentation](https://docs.scipy.org/doc/scipy/reference/stats.html)
- [Test d'hypothèse - Khan Academy](https://fr.khanacademy.org/)

### Power BI
- [Tutoriels Power BI - Microsoft Learn](https://learn.microsoft.com/fr-fr/power-bi/)
- [Syntaxe DAX](https://learn.microsoft.com/fr-fr/dax/dax-syntax-reference)

### Données
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Nettoyage de données - Real Python](https://realpython.com/)

---

## 📞 Support et questions

Pour toute question ou problème :
1. 📝 Consulter ce README et le dossier `powerbi/queries/`
2. 🔍 Vérifier les notebooks pour des exemples d'implémentation
3. 📧 Contacter l'équipe analytique

---

## 📄 Licence

Ce projet est fourni à titre d'exemple d'analyse marketing. Libre d'utilisation et de modification à des fins pédagogiques ou professionnelles.

---

**Dernière mise à jour :** Avril 2026  
**Version :** 1.0
