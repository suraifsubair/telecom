# PUSL2076 Group Project — Person 2 Guide (Modeling & Clustering)

**Role:** Predictive Modeling (Classification & Clustering) & Evaluation\
**Project:** Telco Customer Churn Analysis (`PUSL2076_Group`)

---

## 1. Your Responsibilities

You are responsible for building, training, and evaluating the supervised classification models and unsupervised clustering models using the cleaned dataset (`clean.rds`), as well as exporting performance comparisons, cluster profiles, and evaluation plots.

---

## 2. Assigned Files & Folder Structure

Organize your workspace using the following structure:

```text
member2_modeling/
├── README.md
├── data/
│   └── clean.rds
├── scripts/
│   ├── 04_classification.R
│   └── 05_clustering.R
└── outputs/
    ├── 09_roc_comparison.png
    ├── 10_variable_importance.png
    ├── 11_elbow.png
    ├── 12_silhouette.png
    ├── 13_clusters.png
    ├── model_comparison.csv
    └── cluster_profile.csv
```

### **File Breakdown**

* **Input Data:** `data/clean.rds` (Generated from the data cleaning step)
* **Scripts to Run (in order):**
  1. `scripts/04_classification.R` — Trains classification models, evaluates ROC curves and variable importance, and exports `model_comparison.csv`.
  2. `scripts/05_clustering.R` — Performs customer segmentation clustering (elbow & silhouette analysis) and exports `cluster_profile.csv`.
* **Generated Outputs:**
  * `outputs/09_roc_comparison.png`
  * `outputs/10_variable_importance.png`
  * `outputs/11_elbow.png`
  * `outputs/12_silhouette.png`
  * `outputs/13_clusters.png`
  * `outputs/model_comparison.csv`
  * `outputs/cluster_profile.csv`

---

## 3. GitHub & Google Colab Workflow

### **Step 1: Run & Verify in Google Colab**

1. Open Google Colab and connect to our shared GitHub repository (or upload your `member2_modeling/` folder).
2. Switch the runtime to **R** (`Runtime` $\rightarrow$ `Change runtime type` $\rightarrow$ `R`) or execute via shell commands:

   ```bash
   !git clone https://github.com/<your-username>/PUSL2076-Telco-Churn.git
   %cd PUSL2076-Telco-Churn
   
   !Rscript scripts/04_classification.R
   !Rscript scripts/05_clustering.R
   ```
3. Confirm that plots `09` through `13` along with `model_comparison.csv` and `cluster_profile.csv` are generated inside `outputs/`.

### **Step 2: Push to GitHub**

1. Create and switch to your feature branch:

   ```bash
   git checkout -b feature/member2-modeling
   ```
2. Stage, commit, and push your scripts, `outputs/`, and updated `README.md`:

   ```bash
   git add scripts/04_classification.R scripts/05_clustering.R outputs/09_*.png outputs/10_*.png outputs/11_*.png outputs/12_*.png outputs/13_*.png outputs/model_comparison.csv outputs/cluster_profile.csv README.md
   git commit -m "Add classification and clustering models and evaluation outputs"
   git push origin feature/member2-modeling
   ```
3. Open a **Pull Request (PR)** on GitHub to merge your work into `main`.