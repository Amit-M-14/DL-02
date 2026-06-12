# 🧬 Leukemia Transcriptomics & Machine Learning-Driven Biomarker Discovery

## 📌 Research Overview
This project applies machine learning and statistical dimensionality reduction to high-dimensional transcriptomic (RNA-Sequencing) data to differentiate between acute leukemias and extract critical disease-driving biomarkers. By mapping thousands of genetic features down to predictive clusters, this workflow operates as a computational screening tool to accelerate wet-lab target validation (e.g., qPCR or CRISPR screening) for oncology research.

## 🗄️ Methodology & Data Distribution
The pipeline analyzes the foundational **Gold Standard Leukemia Gene Expression Dataset**, exploring the mRNA expression profiles of patients across thousands of genes.

The workflow explicitly differentiates between two distinct biological phenotypes:
* **ALL** (Acute Lymphoblastic Leukemia)
* **AML** (Acute Myeloid Leukemia)

## 📊 Phase 1: Dimensionality Reduction via PCA
Human transcriptomic profiles naturally exist in thousands of dimensions (one per gene accession). To isolate the baseline biological variance without supervision, a **Principal Component Analysis (PCA)** was executed after Z-score normalization. 

The mathematical compression down to a 2D coordinate space successfully captured a significant portion of overall genetic variance. The unsupervised scatter plot revealed a distinct, natural spatial separation between AML and ALL cohorts, confirming that deep transcriptomic variance correlates robustly with phenotypic diagnoses.

## 🤖 Phase 2: Predictive Ensembles & Feature Importance Mining
A **Random Forest Classifier Ensemble** (100 decision trees) was trained on 80% of the cohort using stratified division to preserve phenotypic distribution. The final predictive matrix was evaluated on an unseen test cohort, achieving an overall diagnostic competency of **88% Accuracy**.

### 📈 Translational Research Performance Metrics:
* **ALL Recall (1.00):** The model achieved 100% sensitivity for ALL, successfully identifying every single positive case. In clinical research workflows, maximizing recall is vital to preventing false negatives.
* **AML Precision (1.00):** Predictions for AML yielded a 0% false-positive rate, showing robust structural differentiation.
* **The Clinical Edge (Top 5 Identified Biomarkers):** Instead of processing thousands of candidate genes manually, the random forest ensemble explicitly calculated the mathematical Gini importance contribution of individual variables, isolating the top 5 heaviest drivers of the disease state:
  1. **Gene Accession 2266** (Importance Contribution: 2.66%)
  2. **Gene Accession 5253** (Importance Contribution: 2.10%)
  3. **Gene Accession 4406** (Importance Contribution: 2.00%)
  4. **Gene Accession 3055** (Importance Contribution: 1.71%)
  5. **Gene Accession 2287** (Importance Contribution: 1.69%)

## 🛠️ Computational Tech Stack
* **Language & Preprocessing:** Python, Pandas, NumPy, Scikit-Learn (StandardScaler)
* **Dimensionality Reduction:** Principal Component Analysis (PCA)
* **Predictive Architecture:** Random Forest Ensemble Classification
* **Visualizations:** Matplotlib & Seaborn
* **Environment Security:** Google Colab Secrets Engine (`KAGGLE_API_TOKEN`)

## 🚀 Replicating the Computational Pipeline
1. Open the `.ipynb` script in Google Colab.
2. In the left-hand sidebar, navigate to the **Secrets Manager** (Key Icon).
3. Insert a new entry named `KAGGLE_API_TOKEN` and input your personal Kaggle API text string to securely grant notebook environment access.
4. Execute all notebook cells sequentially to fetch raw data, map the PCA spaces, train the ensemble, and extract the biomarker importance scores.
