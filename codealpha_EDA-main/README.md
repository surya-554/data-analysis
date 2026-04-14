# 🔍 Exploratory Data Analysis (EDA)

A comprehensive EDA notebook on **Student Performance** data, covering data profiling, univariate/bivariate analysis, outlier detection, hypothesis testing, and regression visualization.

---

## 📁 Dataset

| File | Description |
|------|-------------|
| `StudentPerformance.csv` | Student records including hours studied, sleep hours, previous scores, extracurricular activities, sample papers practiced, and a performance index. |

---

## 📦 Dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading and manipulation |
| `numpy` | Numerical operations |
| `matplotlib` | Plotting |
| `seaborn` | Statistical visualizations |

---

## 🗂️ Notebook Sections

### 1. Data Loading & Inspection
- Load CSV with `pandas`
- Preview rows (`head()`), shape, column names, data types (`info()`)

### 2. Summary Statistics
- Numerical columns: `describe()`
- Categorical columns: `describe(include=['object'])`

### 3. Data Quality Checks
- Missing values: `isnull().sum()`
- Duplicate rows: `duplicated().sum()`

### 4. Univariate Analysis
- Histograms for all numerical columns
- Value counts for all categorical columns with bar charts

### 5. Outlier Detection
- Box plots for every numerical column

### 6. Bivariate Analysis
- Correlation matrix heatmap
- Scatter plot: Sample Papers Practiced vs Performance Index
- Box plot: Hours Studied vs Sleep Hours

### 7. Hypothesis Testing
- Group-level mean comparison: Performance Index by Extracurricular Activities

### 8. Correlation Analysis
- Sleep Hours ↔ Performance Index
- Previous Scores ↔ Performance Index

### 9. Normality Check
- KDE histogram of Performance Index

### 10. Regression Plots
- Sleep Hours vs Performance Index
- Previous Scores vs Performance Index

---

## 🚀 How to Run

1. Place `StudentPerformance.csv` in the same directory as the notebook.
2. Launch Jupyter:
   ```bash
   jupyter notebook EDA_Analyzes.ipynb
   ```
3. Run all cells (`Kernel → Restart & Run All`).

---

## 📂 File Structure

```
├── EDA_Analyzes.ipynb
└── StudentPerformance.csv
```


Author: surya v

