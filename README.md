# Workplace & Demographic Predictors of Mental Health Treatment Seeking

Dataset: OSMI Mental Health in Tech Survey (Kaggle)
File: `mental_health_treatment_analysis.ipynb`
Clean, explore, and statistically model behavioral and workplace predictors of mental health treatment seeking across 1,259 survey responses.

### Steps Performed
- **Age Validation:**
  - Removed 8 implausible age entries (`< 18` or `> 75`, including negative values and extreme outliers).
- **Categorical Standardization:**
  - Consolidated 49 inconsistent free-text gender responses → `Male` (986), `Female` (247), `Other` (18).
- **Missing Data Handling:**
  - Audited missingness across all 27 variables and imputed 18 missing `self_employed` rows.
- **Statistical & Predictive Modeling:**
  - Ran Chi-Square tests of independence across workplace and family predictors (`p < 0.001`).
  - Trained a Logistic Regression classifier on 989 complete cases (80/20 train-test split).

### 📂 Files in this Repository
- `mental_health_treatment_analysis.ipynb` → full Python notebook with code, charts, and statistical outputs
- `README.md` → project overview and summary of findings

### ✅ Key Results
- Rows cleaned from **1,259 → 1,251 valid adult respondents**
- **Family history:** **74.0%** sought treatment vs. **35.4%** without (`Chi-square = 175.96, p < 0.001`)
- **Employer benefits:** **63.8%** with benefits sought treatment vs. **48.2%** without (`Chi-square = 63.70, p < 0.001`)
- **Care options awareness:** **69.0%** aware sought treatment vs. **41.3%** unaware (`Chi-square = 92.91, p < 0.001`)
- **Logistic Regression:** Achieved **77.8% test-set prediction accuracy**
