# crowdfunding-spatial-analysis

# Crowdfunding Spatial Analysis  

This repository brings together experiments and methodologies applied to the analysis of investments in crowdfunding platforms, combining spatial regression and unsupervised machine learning techniques. The goal is to understand how geographic and socioeconomic factors influence investor behavior and identify distinct profiles through clustering.
---
## 🔹 Context
- **Data Sources**:
- **Broota** Platform → Investor Profile Information (age, invested amount, education, etc.).
- **IBGE** → Sociodemographic variables aggregated by municipality.
---

- **Preprocessing**:
- Category Grouping.
- Calculation of Distances between Investors and Companies.
- Integration of Socioeconomic Variables.
- Standardization and Dimensionality Reduction (PCA).

## 🔹 Métodos de Regressão Espacial  
A investigação combina diferentes modelos:  
- **Regressão Linear (OLS)**: linha de base para medir a relação global entre variáveis.  
- **Modelo Autoregressivo Espacial (SAR)**: incorpora dependência espacial nos investimentos.  
- **Geographically Weighted Regression (GWR)**: permite que os coeficientes variem no espaço.  
- **Multiscale Geographically Weighted Regression (MGWR)**: estende o GWR ao considerar múltiplas escalas espaciais.  

---

## 🔹 Métodos de Clusterização  
Para explorar os perfis de investidores, foram aplicadas técnicas de **aprendizado não supervisionado**:  
- **K-means** → segmentação inicial com base em distância euclidiana.  
- **Agglomerative Hierarchical Clustering** → identifica relações hierárquicas entre perfis.  
- **DBSCAN** → detecta clusters de diferentes formas e outliers com base em densidade.  

---

## 🔹 Evaluation
The quality of the models and clusters was compared using classic metrics:
- **Regression**: R², AIC.
- **Clusterization**: Davies-Bouldin Index, Silhouette Score.

---

## 🔹 Discussion
The study seeks to understand how **geographic distance** and **socioeconomic profile** influence investment decisions in crowdfunding, integrating:
- **Spatial analysis** → geographic dependence of investments.
- **Profile clustering** → hidden patterns of investor behavior.

---

##  Repository Structure
- `data/` → input data (investors, companies, IBGE).
- `notebooks/` → experiments with regression and clustering.
- `results/` → outputs, tables, graphs, and clusters obtained.
- `figures/` → flowcharts and illustrative diagrams.

---

## Technologies
- Python (pandas, geopandas, scikit-learn, libpysal, mgwr, matplotlib).
- Jupyter Notebooks for reproducible experimentation.

---

## Contributions
Feel free to open issues or submit pull requests if you'd like to suggest improvements, new methods, or additional analyses.

---

This project is part of an academic investigation in data science applied to alternative finance, focusing on the intersection of regional economics, spatial analysis, and machine learning.

