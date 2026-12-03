<div align="center">

# 📊 McDonald's Market Segmentation Analysis
### Customer perception · Behavioural insights · Data-driven segment discovery

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge" alt="Seaborn" />
  <img src="https://img.shields.io/badge/Unsupervised_Learning-Market_Segmentation-0B8F75?style=for-the-badge" alt="Market segmentation" />
</p>

**An exploratory data science project that segments McDonald's survey respondents using customer perceptions, preferences, visit frequency, and demographic information.**

[Explore the analysis](#-analysis-workflow) · [Review methods](#-segmentation-methods) · [Run the notebook](#-getting-started)

</div>

---

## ✨ Project at a Glance

| 🧾 Survey data | 🧭 Feature analysis | 🧩 Segmentation | 🎯 Segment profiling |
|:---:|:---:|:---:|:---:|
| 1,453 respondents | 11 perception attributes | PCA, K-means, GMM | Behaviour & demographics |

This repository explores the McDonald's market segmentation case study using the supplied `mcdonalds.csv` survey dataset and the `feynnlab.ipynb` analysis notebook.

The objective is to understand how customers perceive McDonald's, identify groups with similar attitudes, and examine how those groups differ in brand liking, visit frequency, age, and gender.

## 🧭 Table of Contents

- [Business Problem](#-business-problem)
- [Dataset](#-dataset)
- [Analysis Workflow](#-analysis-workflow)
- [Segmentation Methods](#-segmentation-methods)
- [Segment Profiling & Target Evaluation](#-segment-profiling--target-evaluation)
- [Repository Structure](#-repository-structure)
- [Technology Stack](#-technology-stack)
- [Getting Started](#-getting-started)
- [Important Findings from the Notebook](#-important-findings-from-the-notebook)
- [Interpretation Notes](#-interpretation-notes)
- [Potential Improvements](#-potential-improvements)

## 🎯 Business Problem

Customers do not all evaluate a restaurant brand in the same way. Some may place more value on taste and convenience, while others may focus on health, price, or food quality.

A single broad marketing message may therefore fail to connect with different customer groups.

This analysis uses survey responses to explore questions such as:

- Which attributes shape customer perceptions of McDonald's?
- Can respondents be grouped by similar food and brand perceptions?
- How stable are different clustering solutions?
- Do identified segments differ in liking, visit frequency, age, or gender?
- Which segments could be worth investigating as potential marketing targets?

The notebook is an exploratory segmentation analysis, not a production customer-targeting system.

## 📁 Dataset

The repository includes `mcdonalds.csv`.

<box></box>

The notebook reports **1,453 rows and 15 columns**, with no missing values in the inspected dataset summary.

### Column groups

| Group | Columns | Description |
|---|---|---|
| Perception attributes | `yummy`, `convenient`, `spicy`, `fattening`, `greasy`, `fast`, `cheap`, `tasty`, `expensive`, `healthy`, `disgusting` | Yes/No customer perceptions |
| Brand attitude | `Like` | Customer's overall liking score |
| Demographic | `Age`, `Gender` | Respondent characteristics |
| Behaviour | `VisitFrequency` | How often the respondent visits |

The first 11 perception variables are converted from Yes/No responses into binary values (`1` and `0`) for dimensionality reduction and clustering.

## 🔬 Analysis Workflow

```mermaid
flowchart TD
    A["📄 McDonald's Survey Dataset<br/>1,453 respondents · 15 columns"]
    B["🔍 Data Exploration<br/>Shape · Types · Missing Values"]
    C["📊 Exploratory Analysis<br/>Age · Gender · Visit Frequency"]
    D["🔢 Encode 11 perception attributes<br/>Yes = 1 · No = 0"]
    E["🧭 Principal Component Analysis<br/>Variance · Loadings · PCA map"]
    F["🧩 K-Means Segmentation<br/>2–8 clusters"]
    G["🧪 Stability Assessment<br/>Repeated runs · Adjusted Rand Index"]
    H["📈 Gaussian Mixture Models<br/>AIC · BIC · ICL"]
    I["👥 Segment Profiling<br/>Liking · Visits · Age · Gender"]
    J["🎯 Target Segment Evaluation<br/>Compare segment characteristics"]

    A --> B --> C --> D --> E
    D --> F --> G
    D --> H
    F --> I
    H --> I
    I --> J

    classDef data fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef explore fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:2px
    classDef model fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px
    classDef business fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px

    class A,B data
    class C,D,E explore
    class F,G,H model
    class I,J business
```

### Step-by-step analysis

<details open>
<summary><strong>1 · Explore the survey data</strong></summary>

The notebook loads the dataset with Pandas and checks its dimensions, data types, sample records, missing values, and descriptive statistics.

It visualizes:
- Respondent age distribution.
- Gender distribution.
- Yes/No response distributions across the 11 perception attributes.
- Visit-frequency counts.

</details>

<details>
<summary><strong>2 · Prepare the perception features</strong></summary>

The first 11 columns are selected as perception features. The notebook maps `"Yes"` to `1` and all other responses to `0`, producing a numeric matrix for PCA and clustering.

</details>

<details>
<summary><strong>3 · Reduce dimensions with PCA</strong></summary>

Principal Component Analysis is applied to the 11 binary perception attributes. The notebook calculates:
- Standard deviation of principal components.
- Proportion and cumulative proportion of explained variance.
- Component rotation/loadings.
- A two-dimensional PCA score plot with the original attribute directions.

PCA helps visualize patterns in a high-dimensional feature set.

</details>

<details>
<summary><strong>4 · Discover segments with K-means</strong></summary>

K-means clustering is evaluated for solutions ranging from 2 to 8 clusters. The notebook records cluster sizes and inertia, repeats clustering runs, and compares assignments using the Adjusted Rand Index.

</details>

<details>
<summary><strong>5 · Compare probabilistic segments</strong></summary>

Gaussian Mixture Models are fitted for 2–8 components. The notebook records convergence, log-likelihood, AIC, BIC, and ICL to explore alternative probabilistic segment structures.

</details>

<details>
<summary><strong>6 · Profile and evaluate customer groups</strong></summary>

The notebook explores cluster characteristics through attribute profiles, liking scores, visit frequency, gender composition, and age distributions. It also uses a decision tree to explore variables associated with membership in one selected cluster.

</details>

## 🧩 Segmentation Methods

The project explores multiple complementary methods rather than relying on a single algorithm.

| Method | Purpose in the notebook |
|---|---|
| Principal Component Analysis (PCA) | Reduce the 11 perception features into principal components and inspect their structure |
| K-means clustering | Assign respondents to groups based on similarities in perception features |
| Adjusted Rand Index (ARI) | Compare cluster assignments across repeated K-means runs |
| Gaussian Mixture Model (GMM) | Explore probabilistic clustering with different numbers of components |
| AIC / BIC / ICL | Compare fitted mixture-model configurations |
| Hierarchical clustering | Group the perception attributes based on their encoded patterns |
| Decision Tree Classifier | Explore which profile variables help distinguish a selected cluster |

## 👥 Segment Profiling & Target Evaluation

After clustering, the notebook examines whether the groups differ in meaningful ways.

| Analysis | What it helps investigate |
|---|---|
| Attribute profile plots | Which perceptions are more common within each group |
| Liking-score crosstabs and mosaic plots | How brand liking varies by segment |
| Gender mosaic plot | How gender composition differs across clusters |
| Age box plots | Whether customer age distributions differ |
| Visit-frequency means | Which groups report more frequent visits |
| Segment evaluation scatter plot | Compare segments by average liking and visit frequency, with marker size representing female share |

These analyses can help translate statistical segments into potential customer profiles. The labels and marketing meaning of each segment should be assigned only after reviewing the actual segment-level statistics and plots.

## 🗂️ Repository Structure

<details open>
<summary><strong>📁 Expand repository files</strong></summary>

```text
feynn-lab-Market-Segmentation-Analysis/
│
├── README.md             # Project documentation
├── feynnlab.ipynb        # Exploratory analysis and segmentation notebook
└── mcdonalds.csv         # Survey dataset (1,453 respondents)
```

</details>

## 🧰 Technology Stack

| Technology | Role |
|---|---|
| Python | Analysis and modelling |
| Pandas | Data loading, transformation, and aggregation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical plots |
| Scikit-learn | PCA, K-means, Gaussian Mixture Models, and decision tree |
| SciPy | Hierarchical clustering and dendrograms |
| Statsmodels | Segment-specific OLS regression |
| Patsy | Formula-based design matrices |
| Jupyter Notebook | Interactive analysis environment |

## 🚀 Getting Started

### Prerequisites

- Python 3.9 or later.
- Jupyter Notebook or JupyterLab.
- The libraries listed in the technology stack.

### 1. Clone the repository

```bash
git clone https://github.com/bhaskar0402/feynn-lab-Market-Segmentation-Analysis.git
cd feynn-lab-Market-Segmentation-Analysis
```

### 2. Create a virtual environment

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install the dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy statsmodels patsy jupyter
```

### 4. Open the notebook

```bash
jupyter notebook feynnlab.ipynb
```

### ⚠️ Update the dataset path

The notebook currently references an absolute path from the original development machine:

```python
file_path = '/Users/bhaskaradhikari/feynn case study/mcdonalds.csv'
```

For portability, replace it with a path relative to the notebook/repository:

```python
from pathlib import Path
import pandas as pd

file_path = Path("mcdonalds.csv")
mcdonalds_data = pd.read_csv(file_path)
```

Run the notebook cells in sequence after updating the path.

## 📌 Important Findings from the Notebook

The following values are taken from the notebook's saved execution output:

<box border radius="lg" padding={3} gap={3}>
  <grid columns={2} gap={3}>
    <grid-item>
      <title size="2xl" color="default" tabularNums>1,453</title>
      <caption>Survey respondents</caption>
    </grid-item>
    <grid-item>
      <title size="2xl" color="default" tabularNums>15</title>
      <caption>Dataset columns</caption>
    </grid-item>
    <grid-item>
      <title size="2xl" color="default" tabularNums>11</title>
      <caption>Perception features used for clustering</caption>
    </grid-item>
    <grid-item>
      <title size="2xl" color="default" tabularNums>2</title>
      <caption>Most stable K-means solution in the saved ARI comparison</caption>
    </grid-item>
  </grid>
</box>

### Gender distribution

The notebook's code comment records 788 female and 665 male respondents.

### K-means stability comparison

The saved output reports these average Adjusted Rand Index scores from repeated clustering runs:

| Number of clusters | Average ARI |
|---:|---:|
| 2 | 1.000 |
| 3 | 0.966 |
| 4 | 0.843 |
| 5 | 0.748 |
| 6 | 0.765 |
| 7 | 0.732 |
| 8 | 0.675 |

<Chart content={{"chartType":"bar","meta":{"title":"K-means stability by number of clusters","description":"Average Adjusted Rand Index recorded in the notebook's saved output. Higher values indicate more consistent assignments across repeated runs."},"xKey":"clusters","series":[{"dataKey":"ari","label":"Average ARI","valueFormat":"raw"}],"yAxisMin":0,"yAxisMax":1,"data":[{"clusters":"2","ari":1.0},{"clusters":"3","ari":0.966},{"clusters":"4","ari":0.843},{"clusters":"5","ari":0.748},{"clusters":"6","ari":0.765},{"clusters":"7","ari":0.732},{"clusters":"8","ari":0.675}]}}/>

**Interpretation:** In this saved comparison, the 2-cluster solution has the highest average stability score. This is a stability result, not proof that two segments are automatically the best business solution.

### A separate four-cluster profile

The notebook later fits a four-cluster K-means model for profiling and target-segment evaluation. This is a separate analytical choice; it should not be confused with the earlier stability comparison that favoured two clusters.

## ⚠️ Interpretation Notes

- Cluster IDs such as `0`, `1`, `2`, and `3` are arbitrary model labels. They do not inherently represent customer types.
- Stability, cluster separation, interpretability, and business usefulness are different criteria. A stable solution is not automatically the most actionable one.
- The notebook includes several experimental model comparisons and plots. Review the assumptions and outputs before using them for business decisions.
- Some cells contain machine-specific file paths; update them before running on another computer.
- The notebook's segment-level stability plotting code should be validated before interpreting it as a formal stability measure.
- The mixture-model entropy calculation uses a summed entropy expression; confirm the intended normalization and ICL convention before comparing criteria across models.

## 🚧 Potential Improvements

- Add a reusable preprocessing pipeline and validate categorical encodings.
- Standardize the clustering workflow and compare multiple random seeds consistently.
- Report silhouette scores and additional internal cluster-validation metrics.
- Compare 2- and 4-segment solutions using both statistical and business criteria.
- Add concise, evidence-based names and descriptions for each segment.
- Build a final executive summary with recommended marketing actions tied to segment evidence.
- Remove machine-specific paths and add a `requirements.txt` file for reproducibility.
- Add a clean notebook output/export section for charts and segment summaries.

---

<div align="center">

**A customer analytics and unsupervised learning project using Python.**

</div>
