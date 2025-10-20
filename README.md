# 🧪 Malonic Acid Detection

A reproducible **analytical ML** project for **detecting and quantifying malonic acid** from sensor/spectral data (e.g., **UV‑Vis / FT‑IR / Raman / Electrochemical** signals).  
Includes end‑to‑end preprocessing, chemometric feature extraction, model training (**PLS‑R, SVR, XGBoost, 1D‑CNN**), and rigorous validation (**R², RMSE, MAE**, LoD/LoQ estimation).

> ⚠️ **Note**: Replace modality‑specific details (UV‑Vis/IR/echem) with what you actually used and cite your data source or instrument model in the README.

---

## 📖 Overview
This repository demonstrates a complete pipeline for **concentration estimation** (regression) and optional **binary detection** (classification) of **malonic acid** in aqueous samples.  
It follows chemometrics best practices: **baseline correction, smoothing, normalization**, dimensionality reduction (PCA), and **calibration/validation** with time‑split or K‑fold CV.

**Highlights**
- Clean separation of **data → features → models → evaluation**
- Leakage‑safe pipelines (fit transforms on **train** only)
- Both **classical chemometrics** (PLS‑R) and **modern ML** (SVR/XGBoost/1D‑CNN)
- LoD/LoQ estimation and calibration curve reporting

---

## 🗂️ Dataset
Default layout under `data/`:
```
data/
├─ spectra.csv              # rows=samples, cols=wavenumbers/wavelengths or sensor channels
├─ meta.csv                 # sample_id, temperature, pH, replicate, etc. (optional)
└─ targets.csv              # sample_id, concentration_mM  (or µg/mL)
```
> If your inputs are multiple files per sample (e.g., raw `.txt` spectra), keep them under `data/raw/` and provide a loader in `src/data.py`.

---

## 🔧 Preprocessing & Chemometrics
- **Denoising**: Savitzky–Golay smoothing (window/polynomial)
- **Baseline correction**: asymmetric least squares / rubber band
- **Normalization**: SNV, area/peak normalization, min‑max or standardization
- **Spectral selection**: ROI trimming; optional derivatives (1st/2nd) for UV‑Vis/IR
- **Dimensionality reduction**: **PCA** (for visualization) or **PLS** latent variables
- **Split policy**: grouped splits if replicates exist; otherwise K‑fold CV

All steps live **inside** `sklearn.Pipeline` to avoid leakage.

---

## 🧠 Models
- **PLS‑Regression** (chemometrics baseline; choose `n_components` by CV)
- **SVR** (RBF) with feature scaling
- **Random Forest / XGBoost** (non‑linear tabular learners)
- **1D‑CNN** (optional) for raw spectral sequences

For **binary detection** (present/absent), use Logistic Regression/SVM on engineered features.

---

## 📈 Evaluation
Regression metrics (primary):
- **R²**, **RMSE**, **MAE**
- **Calibration plots** (predicted vs. reference)
- **Residual analysis** (heteroscedasticity, outliers)

Detection metrics (optional):
- **ROC‑AUC**, **PR‑AUC**, **F1** at tuned threshold

Analytical figures:
- **LoD/LoQ** (e.g., LoD = 3·σ_blank / slope; LoQ = 10·σ_blank / slope)

**Example Results (replace with your numbers):**
| Model | R² (CV) | RMSE (mM) | MAE (mM) |
|------|--------:|----------:|---------:|
| PLS‑R (n=8) | 0.94 | 0.12 | 0.09 |
| SVR (RBF)   | 0.96 | 0.10 | 0.08 |
| XGBoost     | 0.97 | 0.09 | 0.07 |
| 1D‑CNN      | **0.98** | **0.08** | **0.06** |

---

## 🧩 Repository Structure (suggested)
```
Malonic-Acid-Detection/
├─ notebooks/
│  ├─ 01_eda_and_preprocess.ipynb
│  ├─ 02_plsr_svr_xgb.ipynb
│  └─ 03_cnn_and_calibration.ipynb
├─ src/
│  ├─ data.py          # loaders, splitters, reproducible seeds
│  ├─ preprocess.py    # smoothing/baseline/normalization inside Pipeline
│  ├─ features.py      # PCA/PLS features & ROI trimming
│  ├─ models.py        # PLSR/SVR/XGB/1D-CNN builders
│  ├─ train.py         # training loops + CV
│  ├─ eval.py          # metrics, calibration curve, LoD/LoQ
│  └─ viz.py           # spectra plots, residuals
├─ reports/figures/    # saved plots (EDA, calibration, residuals)
├─ data/               # (gitignored) raw & processed
├─ requirements.txt
├─ .gitignore
└─ README.md
```

---

## ⚙️ Setup & Usage
1) **Clone & install**
```bash
git clone https://github.com/ziaee-mohammad/Malonic-Acid-Detection.git
cd Malonic-Acid-Detection
pip install -r requirements.txt
```

2) **Run notebooks** (EDA → models → calibration)
```bash
jupyter notebook
```

3) **(Optional) Scripts**
```bash
python -m src.train --model plsr --pls_components 8
python -m src.train --model svr  --C 10 --gamma 0.05
python -m src.train --model xgb  --n_estimators 800 --max_depth 6
python -m src.eval  --report
```

---

## 📦 Requirements (example)
```
pandas
numpy
scikit-learn
scipy
matplotlib
seaborn
xgboost
torch              # only if using 1D-CNN
torchvision
```

---

## ✅ Good Practices
- Fix seeds; log instrument settings and sample preparation
- Use **nested CV** when tuning hyperparameters to avoid optimistic bias
- Keep preprocessing strictly within the training folds
- Document LoD/LoQ methodology and units (mM, mg/L, etc.)
- Version data & metadata for traceability

---

## 🏷 Tags
```
data-science
machine-learning
chemometrics
spectroscopy
uv-vis
ftir
raman
electrochemistry
regression
analytical-chemistry
```

---

## 👤 Author
**Mohammad Ziaee** — Computer Engineer | AI & Data Science  
📧 moha2012zia@gmail.com  
🔗 https://github.com/ziaee-mohammad
👉 Instagram: [@ziaee_mohammad](https://www.instagram.com/ziaee_mohammad/)

---

## 📜 License
MIT — free to use and adapt with attribution.
