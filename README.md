# Leakage-Aware Intrusion Detection on CIC-IDS2017

**Deep Learning in Cybersecurity · Assignment 1 · CS2432**

A reproducible comparison of classical machine learning and a PyTorch neural network for detecting malicious network traffic, with an explicit investigation of data leakage.

| Project | Details |
| --- | --- |
| University | Astana IT University |
| Students | Aldemkhan Shapagat · Akniet Kadyr |
| Instructor | Abdulla Aigerim |
| Dataset | CIC-IDS2017 (MachineLearningCSV) |
| Task | Binary classification: benign traffic vs. attack traffic |

## Project overview

The aim of this assignment is to build an intrusion detection pipeline that evaluates models fairly. We audited the original dataset, removed duplicate and ambiguous flows, prevented overlap between training and evaluation sets, and compared three classifiers on the same cleaned partitions.

The project also investigates what happens when data preparation is deliberately performed incorrectly. Rather than assuming that leakage always improves every metric, we report the actual difference between the clean and naive experimental pipelines.

**2,830,743** original flows · **2,199,160** cleaned flows · **62** final model features · **3** model families

## What we implemented

| Task | Completed work |
| --- | --- |
| 1 — Data audit | Verified the archive checksum; inspected class distribution, duplicated and conflicting records, invalid values, redundant features and label encoding. |
| 2 — Data preparation | Removed the destination port and redundant columns, normalized labels, handled invalid values, deduplicated flows and created stratified 70/15/15 splits. Fitted statistical preprocessing only on the training set. |
| 3 — Classical baselines | Trained Logistic Regression and Histogram Gradient Boosting; selected hyperparameters on validation AP and refitted on the full training set. |
| 4 — PyTorch MLP | Implemented a two-hidden-layer network with ReLU, dropout, weighted BCE loss, Adam, weight decay and early stopping. Repeated training with seeds 42, 43 and 44. |
| 5 — Evaluation | Compared test metrics, plotted learning curves and a confusion matrix, examined per-attack detection and inspected ten misclassified flows (five false negatives and five false positives). |
| 6 — Leakage experiment | Compared a clean pipeline with a deliberately naive pipeline, measured duplicate overlap and interpreted metric changes. |

### Experimental pipeline

```text
CIC-IDS2017 archive
       │
       ▼
Data integrity check and quality audit
       │
       ▼
Column removal, label repair and deduplication
       │
       ▼
Stratified train / validation / test split
       │
       ▼
Train-only preprocessing ──► LR / Gradient Boosting / PyTorch MLP
                                      │
                                      ▼
                             Validation-based selection
                                      │
                                      ▼
                             Held-out test evaluation
```

## Technologies used

| Technology | Version | Purpose |
| --- | --- | --- |
| Python | 3.9.13 (recorded kernel) | Programming language |
| PyTorch | 2.8.0+cpu | Neural network and custom training loop |
| scikit-learn | 1.6.1 | Preprocessing, baselines, splits and metrics |
| pandas | 2.3.3 | Dataset loading, audit and results tables |
| NumPy | 2.0.2 | Numerical operations and random seeds |
| SciPy | 1.13.1 | Scientific computing dependency |
| Matplotlib | 3.9.4 | Learning curves and confusion matrix |
| JupyterLab | 4.5.11 | Interactive development and reproducible notebook |
| Git / GitHub | — | Version control and collaboration |
| Overleaf / LaTeX | IEEEtran | Academic report |

Exact direct dependencies are pinned in `requirements.txt`; the complete supplied Windows package inventory is in `environment.txt`.

## Key results

Performance on the clean test partition (329,874 flows). Average precision (AP) is the primary metric. All metrics below are proportions, rounded to six decimal places.

| Model | AP | F1 | Precision | Recall | FPR |
| --- | ---: | ---: | ---: | ---: | ---: |
| Logistic Regression | 0.970210 | 0.906470 | 0.928634 | 0.885339 | 0.012278 |
| **Histogram Gradient Boosting** | **0.999903** | **0.997172** | **0.998073** | **0.996272** | **0.000347** |
| PyTorch MLP (mean of 3 seeds) | 0.998305 | 0.983842 | 0.985711 | 0.982020 | 0.002578 |

The gradient boosting model achieved the highest test AP and F1. It correctly identified 50,239 attack flows, missed 188 attacks and produced 97 false positives. The MLP also performed strongly, but its average training cost was higher. The reported MLP metrics are averages across independent runs, not ensemble predictions.

### Learning curves

![Training and validation learning curves for MLP seeds 42, 43 and 44](results/curves.png)

*Weighted binary cross-entropy and validation average precision across the three recorded training runs.*

### Confusion matrix

![Confusion matrix for the best-performing gradient boosting detector](results/matrix.png)

### What the leakage experiment revealed

The naive test partition included **58,676 exact raw-feature copies** found in training. Despite this contamination, precision decreased from 0.998073 to 0.996071 and FPR increased from 0.000347 to 0.000965. The naive experiment also retains conflicting labels and changes the evaluated population; therefore, the comparison does not isolate the causal effect of leakage and cannot establish independent generalization.

## Dataset and reproducibility

Download the official **CIC-IDS2017 MachineLearningCSV** archive and checksum from the [University of New Brunswick dataset page](https://www.unb.ca/cic/datasets/ids-2017.html).

Create a local `data/` folder and place both files inside:

```text
data/
├── MachineLearningCSV.zip
└── MachineLearningCSV.md5
```

Do not extract the ZIP. The notebook reads its eight CSV files directly. Expected archive MD5: `4f83860afbf29cac8163854095bf6cf7`.

The dataset is not distributed in the repository or Moodle archive.

| Partition | Flows | Share |
| --- | ---: | ---: |
| Train | 1,539,412 | 70% |
| Validation | 329,874 | 15% |
| Test | 329,874 | 15% |
| **Total** | **2,199,160** | **100%** |

- Split seed: **42** (NumPy and scikit-learn).
- MLP training seeds: **42, 43, 44** (PyTorch and NumPy).
- Pre-imputation feature-hash overlap: **0 / 0 / 0** across train–validation, train–test and validation–test, as recorded by the notebook.
- Split manifest: `results/manifest.npz`. The arrays `train`, `validation` and `test` contain zero-based positions in the original concatenation of CSV files sorted by filename, not renumbered cleaned rows.
- Model thresholds and MLP early stopping are selected on validation only.

### Hardware and runtime

| Parameter | Configuration |
| --- | --- |
| CPU | 13th Gen Intel Core i5-13420H |
| RAM | 15.71 GiB reported physical memory (approximately 16 GiB) |
| OS | Windows, build 10.0.26300 |
| PyTorch | CPU-only, thread limit 4 |
| Recorded total runtime | 53.07 minutes |
| Estimated time for a new run | 60–90 minutes, depending on hardware |

**Environment note:** the archived notebook metadata records Python 3.9.13. The assignment specifies Python 3.10 or newer. The following fresh-environment commands target Python 3.11, but the supplied full-data results have not been independently rerun under that version.

## Getting started

### 1. Clone the repository

Open PowerShell:

```powershell
git clone https://github.com/1111shapon-code/DLC_Assignment1.git
cd DLC_Assignment1
```

If you are using an extracted project archive, open that folder instead. Back up the executed notebook and saved results before rerunning.

### 2. Prepare the Python environment

Install Python 3.11 if it is not already available. On the original machine, the existing working virtual environment may be reused to inspect the recorded outputs.

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --index-url https://download.pytorch.org/whl/cpu torch==2.8.0+cpu
python -m pip install -r requirements.txt
python -m pip freeze
```

Compare the installed package versions with `environment.txt`. Full compatibility of all frozen transitive dependencies with the newer Python interpreter has not been independently verified.

### 3. Verify the dataset archive

Place the downloaded files in `data/` and compare the checksum:

```powershell
Get-FileHash .\data\MachineLearningCSV.zip -Algorithm MD5
Get-Content .\data\MachineLearningCSV.md5
```

The notebook also recomputes and checks the MD5 automatically.

### 4. Execute the notebook

```powershell
python -m jupyter lab
```

Open `DLC.ipynb`, restart the kernel, select **Run All** and save the outputs after completion. Run Tasks 1–6 in order: audit, cleaning and split, baselines, MLP, test evaluation, then the separate leakage experiment.

### 5. Verify saved results

```powershell
python verify_results.py
```

This checks the saved manifest, result CSVs, notebook output consistency and checkpoint-container integrity. It is not an independent full-data retraining test.

## Project structure

```text
DLC_Assignment1/
├── DLC.ipynb                  # Executed notebook: Tasks 1–6
├── README.md                  # Project documentation and run guide
├── requirements.txt           # Pinned direct dependencies
├── environment.txt            # Supplied full pip freeze
├── git-log.txt                # Recorded Git history
├── verify_results.py          # Saved-artifact checks
├── verification.txt           # Verification summary
├── .gitignore                 # Excludes dataset and local environment
├── Report/
│   └── DLC_A1_Aldemkhan_Kadyr.pdf
└── results/
    ├── audit.csv
    ├── audit_by_day_label.csv
    ├── manifest.npz
    ├── metrics.csv
    ├── attacks.csv
    ├── leakage.csv
    ├── curves.png
    ├── matrix.png
    ├── mlp_42.pt
    ├── mlp_43.pt
    └── mlp_44.pt
```

The tree shows the intended final repository layout. The Moodle submission archive stores the PDF in its root instead of `Report/`. Running the notebook also generates `results/inspect_locally.csv` for local error analysis; do not publish this per-flow export.

## Team and academic disclosure

| Team member | Report and defence responsibilities |
| --- | --- |
| Aldemkhan Shapagat | Tasks 1–3: data audit, cleaning, split manifest and classical baselines |
| Akniet Kadyr | Tasks 4–6: MLP, evaluation, error analysis and leakage experiment |

Both members cover the integrated project. These responsibilities are a review/defence allocation; the supplied Git history does not establish individual historical authorship.

Recorded team Git references: `6145f41` (Initial commit), `d656f92` (dlc1). Repository: [1111shapon-code/DLC_Assignment1](https://github.com/1111shapon-code/DLC_Assignment1).

ChatGPT assistance with guidance, code, interpretation, English drafting and report formatting is disclosed in Appendix B. Generative AI use is subject to instructor authorization under the assignment policy; authorization status is not documented in the supplied materials.

## References

- Canadian Institute for Cybersecurity, University of New Brunswick: [CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html).
- D. Arp et al., *Dos and Don'ts of Machine Learning in Computer Security*, USENIX Security, 2022.
- G. Engelen, V. Rimmer and W. Joosen, *Troubleshooting an Intrusion Detection Dataset: the CICIDS2017 Case Study*, IEEE Security and Privacy Workshops, 2021.

---

*Deep Learning in Cybersecurity — Assignment 1 | Aldemkhan Shapagat & Akniet Kadyr*
