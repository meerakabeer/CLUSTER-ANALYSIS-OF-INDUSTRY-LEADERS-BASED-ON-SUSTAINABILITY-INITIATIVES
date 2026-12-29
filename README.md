# CLUSTER-ANALYSIS-OF-INDUSTRY-LEADERS-BASED-ON-SUSTAINABILITY-INITIATIVES
An ESG analytics project using Python and unsupervised machine learning to cluster 2,302 companies across five industries (2010–2023). Applies K-means, Hierarchical Clustering, GMM and PCA to identify sustainability leaders, assess ESG maturity, uncover performance gaps and deliver data-driven insights through interactive visualisations.
# Cluster Analysis of Industry Leaders Based on Sustainability Initiatives

## Project Overview

This project explores corporate sustainability performance across five major industries using unsupervised machine learning and business analytics. It focuses on Environmental, Social and Governance (ESG) performance to identify distinct sustainability profiles, evaluate corporate sustainability maturity, and uncover performance gaps between industry leaders and laggards.

Traditional ESG rankings rely heavily on aggregate scores, which may overlook differences in sustainability progress, reporting consistency and historical performance. This project addresses this limitation by developing a multidimensional clustering framework that incorporates both current ESG performance and historical trends.

The project was developed as part of an MSc Business Analytics dissertation at the University of Greenwich.

## Project Objectives

- Identify distinct groups of companies based on their ESG performance using unsupervised machine learning.
- Evaluate the sustainability maturity and historical performance of the identified clusters.
- Investigate differences in ESG improvement, performance stability and disclosure history.
- Identify sustainability leaders, laggards and performance gaps across industries.
- Develop data-driven insights and strategic recommendations for corporate sustainability improvement.

## Dataset

The project uses a secondary dataset published by Rojo Suárez and Alonso-Conde (2024), obtained from the Mendeley Data repository. The dataset combines Refinitiv ESG scores with corporate financial market information.

**Dataset characteristics:**

- Original dataset: 5,619 publicly listed companies.
- Final analytical sample: 2,302 companies.
- Study period: January 2010 to December 2023.
- Geographical coverage: United States, China, Eurozone and Japan.
- Data frequency: Monthly observations covering 168 months.

The analysis focuses on five industries: Energy, Automobiles, Technology, Consumer Goods/Apparel and Financials.

The dataset contains ESG scores, total return indices, market capitalisation, dividend yields, industry classification codes, exchange rates and risk-free rates.

**Data source:** https://doi.org/10.17632/x9m7bdncps.1

## Methodology

The project follows a quantitative, exploratory research approach implemented through a structured Python-based analytical workflow.

### 1. Data Cleaning and Preprocessing

Raw datasets are inspected for missing values, invalid observations and inconsistencies. Companies are classified into the five selected industries using Standard Industrial Classification (SIC) codes.

Monthly ESG observations are converted into annual records to reduce repeated information. Companies with fewer than three annual ESG observations are excluded to ensure sufficient historical information for feature engineering.

### 2. Feature Engineering

Four company-level features are developed from historical ESG scores:

| Feature | Description |
|---|---|
| ESG Maturity | Most recent available annual ESG score |
| ESG Momentum | Annual rate of change in ESG performance |
| ESG Volatility | Variability in annual ESG score changes |
| Disclosure Tenure | Number of years with available ESG observations |

Feature standardisation is performed using StandardScaler to ensure comparable measurement scales and prevent individual variables from disproportionately influencing clustering outcomes.

Financial variables are retained separately for post-clustering analysis.

### 3. Exploratory Data Analysis

Exploratory Data Analysis (EDA) examines feature distributions, correlations, geographical representation, industry differences and historical sustainability trends.

Histograms, boxplots, correlation heatmaps and balanced-panel trend visualisations provide insights into the underlying characteristics of the dataset.

### 4. Machine Learning and Model Validation

Three unsupervised machine learning algorithms are implemented:

- **K-means Clustering:** Primary model for identifying sustainability profiles.
- **Ward Hierarchical Clustering:** Comparative model for examining hierarchical relationships.
- **Gaussian Mixture Model:** Probabilistic approach for evaluating alternative cluster structures.

Model performance is assessed using the Silhouette Coefficient, Calinski–Harabasz Index, Davies–Bouldin Index and Adjusted Rand Index.

Repeated subsampling and feature sensitivity analysis are conducted to evaluate cluster robustness. Principal Component Analysis (PCA) is applied for two-dimensional visualisation of the clustering results.

## Key Findings

The selected K-means model identifies three distinct corporate sustainability profiles:

- **Cluster 1 – Stalling Low Scorers:** Companies characterised by relatively low ESG maturity and limited sustainability improvement.
- **Cluster 2 – Fast Improvers:** Companies demonstrating moderate ESG maturity and comparatively rapid improvement.
- **Cluster 3 – Established Leaders:** Companies exhibiting higher ESG maturity and longer sustainability reporting histories.

Energy demonstrates the highest representation of established sustainability leaders. The findings also highlight considerable variation within industries, demonstrating why company-level benchmarking can provide more meaningful insights than industry averages alone.

Financial performance indicators are examined across clusters to explore associations between sustainability characteristics, company size and market outcomes.

## Interactive Analytics and Visualisation

The Jupyter Notebook incorporates interactive analytical features, including:

- Industry-to-industry comparison dashboards.
- Interactive PCA cluster maps.
- Dynamic cluster-number exploration.
- Standardised cluster heatmaps and radar charts.
- Industry benchmarking and performance gap analysis.
- Interactive sustainability laggard identification.

## Technologies and Libraries

- **Programming:** Python
- **Development Environment:** Jupyter Notebook
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Statistical Analysis:** SciPy
- **Data Visualisation:** Matplotlib, Seaborn, Plotly
- **Interactive Components:** IPywidgets

## Business Applications

The framework supports corporate sustainability benchmarking, ESG performance monitoring, strategic decision-making and the identification of improvement opportunities. It enables organisations, investors and sustainability professionals to compare companies using historical performance characteristics rather than relying exclusively on aggregate ESG rankings.

## Limitations and Future Scope

The dataset contains aggregate ESG scores rather than separate environmental, social and governance pillar scores. Consequently, individual ESG strategic priorities cannot be directly assessed. Differences in reporting coverage and industry representation may also influence clustering outcomes.

Future research could incorporate pillar-level ESG indicators, carbon emissions, sustainability disclosures and additional financial variables to develop more comprehensive corporate sustainability profiles.
