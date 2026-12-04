# Predicting Breast-Tumor Receptor Status from Gene Activity (TCGA-BRCA)

**HAI 2026 Final Group Project** — Shajeel Rehman (MS Biomedical Informatics), Missy Brandt (MD/MSCI), Pavan Kulkarni (MS Data Science)

> **The final notebook is [`TCGA_BRCA_Receptor_Prediction_V10.ipynb`](TCGA_BRCA_Receptor_Prediction_V10.ipynb).** It runs from the raw files to the conclusion and **already contains all its outputs** (tables and figures), so it can be read on GitHub without running anything. `TCGA_BRCA_Receptor_Prediction_V9.ipynb` and the zip files are from an earlier, three-gene version of the analysis (see "Repository contents").

## 1. Question
Breast-cancer treatment depends on three laboratory results for each tumor: **Estrogen Receptor (ER)**, **Progesterone Receptor (PR)** and **HER2**. Can bulk tumor RNA sequencing (gene activity) **predict each result (Positive / Negative)**? We start with the three genes that make these receptors (**ESR1, PGR, ERBB2**) and then test whether the rest of the ~60,000 genes improve prediction.

## 2. Data
* **Source:** National Cancer Institute **Genomic Data Commons**, project **TCGA-BRCA** (open access) — <https://portal.gdc.cancer.gov/projects/TCGA-BRCA>
* **Gene activity:** RNA-seq STAR-Counts files, column `tpm_unstranded` (Transcripts Per Million), primary tumors only. 1,111 files listed, **1,110 downloaded**; **60,660 genes** per file (Ensembl IDs, GENCODE v36).
* **Labels:** 1,097 clinical XML files (Biospecimen Core Resource) with ER, PR and HER2 results (HER2 from immunohistochemistry score/status and in-situ hybridization).
* **Analysis table:** **1,094 patients** (one profile per patient) × 60,660 genes, plus three Positive/Negative labels.

| | Positive | Negative | Left out (no clear answer) | Patients used |
| --- | --- | --- | --- | --- |
| ER | 806 | 237 | 51 | 1,043 |
| PR | 697 | 343 | 54 | 1,040 |
| HER2 | 151 | 752 | 191 | 903 |

HER2 follows the proposal rule (IHC 3+ Positive, 0/1+ Negative, 2+ resolved by in-situ hybridization or excluded; unclear or conflicting results excluded). The raw data is **not stored in this repository** because of its size (RNA files ≈ 4.4 GB) — see "Getting the data".

## 3. Method (all inside the notebook)
1. **Prepare and clean:** inventory files, parse clinical XML (main record only), apply the label rules, keep one primary-tumor profile per patient, build the patient × gene matrix, patient flow diagram.
2. **Explore:** label counts, reasons for missing answers, duplicates, technical quality, ER–PR agreement, marker genes by label, ESR1–PGR collinearity.
3. **Split:** 80% training / 20% hidden test, **by patient**, stratified (seed 42), separately for each receptor.
4. **Recipe (learned from training patients only):** keep genes with TPM > 1 in at least 10% of samples → log2(TPM + 1) → top-k genes by F-test (k tuned) → scaling → model.
5. **Models:** baseline (always guess the commoner answer), logistic regression, random forest, support vector machine; class weights; settings tuned by stratified 5-fold cross-validation.
6. **Gene sets compared:** all genes · all genes **except** ESR1/PGR/ERBB2 · **only** ESR1/PGR/ERBB2 (3 receptors × 3 gene sets × 4 models = 36 runs).
7. **Evaluate once on the hidden test patients:** accuracy, sensitivity, specificity, precision, F1, ROC-AUC, PR-AUC, rare-group recall/F1/PR-AUC, confusion matrices, bootstrap 95% intervals; training-vs-test overfitting check.
8. **Explain:** logistic-regression weights, permutation importance, L1-regularized coefficients, comparison of gene-selection methods.
9. **Save models:** every trained model is saved with its settings and the gene list it expects, and reloaded as a check.

## 4. Results (hidden test patients, from the full run)
ROC-AUC with 95% interval (0.5 = coin flip, 1.0 = perfect). Test groups: ER 209 patients (162 Positive), PR 208 (139 Positive), HER2 181 (**30** Positive).

| Receptor | Model | All genes | All except ESR1/PGR/ERBB2 | Only ESR1/PGR/ERBB2 |
| --- | --- | --- | --- | --- |
| Estrogen Receptor (ER) | Logistic regression | 0.945 (0.88–0.99) | 0.944 (0.88–0.99) | 0.948 (0.90–0.99) |
| Estrogen Receptor (ER) | Random forest | 0.940 (0.88–0.99) | 0.937 (0.87–0.99) | 0.943 (0.89–0.98) |
| Estrogen Receptor (ER) | Support vector machine | 0.935 (0.87–0.99) | 0.936 (0.87–0.98) | 0.932 (0.87–0.98) |
| Progesterone Receptor (PR) | Logistic regression | 0.903 (0.85–0.94) | 0.899 (0.85–0.94) | 0.903 (0.85–0.95) |
| Progesterone Receptor (PR) | Random forest | 0.885 (0.83–0.93) | 0.882 (0.82–0.93) | 0.895 (0.84–0.94) |
| Progesterone Receptor (PR) | Support vector machine | 0.895 (0.84–0.94) | 0.891 (0.84–0.94) | 0.889 (0.83–0.94) |
| HER2 | Logistic regression | 0.841 (0.73–0.92) | 0.839 (0.73–0.92) | 0.895 (0.82–0.96) |
| HER2 | Random forest | 0.852 (0.75–0.95) | 0.860 (0.76–0.95) | 0.873 (0.77–0.95) |
| HER2 | Support vector machine | 0.825 (0.71–0.91) | 0.822 (0.71–0.91) | 0.895 (0.82–0.96) |

**Model chosen by cross-validation for each receptor (all genes):**

| Receptor | Model | Positives in test | AUC | Sensitivity | Specificity | Accuracy |
| --- | --- | --- | --- | --- | --- | --- |
| Estrogen Receptor (ER) | Random forest | 162 | 0.940 | 0.975 | 0.787 | 0.933 |
| Progesterone Receptor (PR) | Random forest | 139 | 0.885 | 0.957 | 0.725 | 0.880 |
| HER2 | Random forest | 30 | 0.852 | 0.533 | 0.993 | 0.917 |

*(A baseline that always guesses the commoner answer has accuracy 0.78 / 0.67 / 0.83 for ER / PR / HER2 and catches none of the rare group.)*

**Main findings**
* Gene activity predicts all three receptor results **well above chance**: ER is easiest (AUC ≈ 0.93–0.95), PR next (≈ 0.88–0.90), HER2 hardest and least certain (≈ 0.82–0.90).
* **The three marker genes carry most of the signal.** For ER and PR, all genes and the three genes alone are equal within the uncertainty; removing the three genes barely changes the score because other genes move together with them. For HER2 the comparison is inconclusive (only 30 Positives in the test group).
* The **less common group** is harder to find than the headline scores suggest (for example HER2-Positive recall 0.53–0.67); see the rare-group table in the notebook.
* Random forest and the support vector machine score ≈ 1.00 on their own training patients, so training scores are not a performance estimate; the hidden test patients are.

## 5. Limitations
* One research cohort (TCGA-BRCA) and **one 80/20 split** — results show generalization within this dataset, not clinical applicability.
* The laboratory results used as labels are imperfect and some are blank, equivocal or conflicting; patients without a clear answer are left out of that question.
* HER2 has few Positives, so HER2 scores and intervals are the least reliable.
* "One profile per patient" uses a documented rule (not formalin-preserved, then first tumor vial) rather than an aliquot-quality measurement.
* Receptor prediction, **not** molecular subtyping; for academic research only, **not validated for clinical use**.

## 6. Getting the data
The notebook expects this folder layout next to it (nothing is hard-coded to one computer):
```
TCGA_BRCA_Receptor_Prediction_V10.ipynb
RNA Gene Sequence/    <- the 1,110 RNA files (*.rna_seq.augmented_star_gene_counts.tsv), in the folders gdc-client creates
Clinical types/       <- the 1,097 clinical files (nationwidechildrens.org_clinical.*.xml)   (unzip "Clinical types.zip")
manifests/            <- gdc_manifest.*161343.txt (RNA), gdc_manifest.*171103.txt (clinical), gdc_sample_sheet.2026-11-05.tsv
```
* **Clinical files:** included here as `Clinical types.zip` (unzip it next to the notebook).
* **Manifests and sample sheet:** in `manifests/` (small files that list exactly which Genomic Data Commons files we used).
* **RNA files (≈ 4.4 GB):** download with the [GDC Data Transfer Tool](https://gdc.cancer.gov/access-data/gdc-data-transfer-tool):
  ```
  gdc-client download -m manifests/gdc_manifest.2026-11-05.161343.txt -d "RNA Gene Sequence" -n 3
  ```
  or use the shared copy: **https://drive.google.com/drive/folders/1YzokxWogWfLVK-o-_Q8TQACY58TcsrR-?usp=drive_link**.

## 7. How to run
1. `python -m venv .venv`, activate it, then `pip install -r requirements.txt` (tested with Python 3.9.6).
2. Put the data in the layout above.
3. Open the notebook (from this folder) and **Run All**. Settings at the top: `N_JOBS` (parallel tuning fits), `REBUILD_EXPRESSION` (re-read all RNA files instead of using the cached matrix), `SAVE_ALL_MODELS`, `DEMO_TASK`. A full run took about 16–18 minutes on a 10-core laptop.
4. Outputs are written to `processed/`, `reports/` (tables and `figures_complete/`) and `models/`.

## 8. Repository contents
| File | What it is |
| --- | --- |
| `TCGA_BRCA_Receptor_Prediction_V10.ipynb` | **Final notebook** (raw files → conclusion, with outputs) |
| `Clinical types.zip` | The 1,097 clinical XML files used for the labels |
| `manifests/` | Genomic Data Commons download lists and sample sheet |
| `requirements.txt` | Python packages and versions |
| `HAI_group_project_proposal.pdf` | The approved project proposal |
| `TCGA_BRCA_Receptor_Prediction_V9.ipynb`, `outputs.zip`, `data.zip`, `output.png`, `readme.rtf` | Earlier version of the analysis (three marker genes only, 554 patients) — kept for reference; **V10 supersedes it** |

## 9. References
Genomic Data Commons — <https://portal.gdc.cancer.gov/> · The Cancer Genome Atlas Breast Invasive Carcinoma (TCGA-BRCA) · scikit-learn, pandas, NumPy, Matplotlib.
