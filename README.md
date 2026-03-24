# 📈 Predict to Invest — MLR Pipeline for Startup Profitability

> A Multiple Linear Regression project to predict startup profits based on R&D, Administration, and Marketing spending.

**Course:** AI (ML | DL) Foundation Course
**Dataset:** 50 Startups

---

## 📌 Problem Statement

 I am a data scientist at a venture capital firm. My team needs to predict which startups will be most profitable based on their spending across R&D, Administration, and Marketing departments.

Build a **Multiple Linear Regression** model, evaluate its accuracy, and present feature importance insights to guide investment decisions.

---

## 📁 Project Structure

```
mlr-project/
├── 02_MLR_Project.ipynb   # Main notebook
├── 50_Startups.csv        # Dataset
├── README.md              # This file
├── pyproject.toml         # uv dependencies
└── .venv/                 # Virtual environment (auto-created)
```

---

## 📊 Dataset

| Column | Type | Description |
|--------|------|-------------|
| R&D Spend | Float | Money spent on Research & Development |
| Administration | Float | Money spent on Administration |
| Marketing Spend | Float | Money spent on Marketing |
| State | Categorical | Startup location |
| **Profit** | Float | **Target variable** |

- **Rows:** 50 startups
- **Target:** Predict `Profit`

---

## 🚀 Getting Started

### Prerequisites
Install [uv](https://docs.astral.sh/uv/) — the fast Python package manager.

**Windows (PowerShell):**
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**Mac/Linux:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

---

### Installation & Run

```bash
# 1. Clone or download the project folder
cd mlr-project

# 2. Initialize uv and install dependencies
uv init
uv add pandas numpy matplotlib seaborn scikit-learn notebook jupyterlab

# 3. Launch Jupyter
uv run jupyter notebook
# or
uv run jupyter lab
```

Then open `02_MLR_Project.ipynb` in the browser and run cells with `Shift + Enter`.

---

## 🔬 ML Pipeline

The notebook follows a complete industry-standard pipeline:

```
Load → EDA → Preprocess → Train → Evaluate → Interpret
```

| Step | Description |
|------|-------------|
| 1 | Import Libraries |
| 2 | Load & Inspect Dataset |
| 3 | Exploratory Data Analysis (EDA) |
| 4 | Data Preprocessing (One-Hot Encoding) |
| 5 | Train / Test Split (80/20) |
| 6 | Train Linear Regression Model |
| 7 | Make Predictions |
| 8 | Evaluate with R², MAE, MSE, RMSE |
| 9 | Visualize Actual vs Predicted & Residuals |
| 10 | Feature Importance Analysis |
| 11 | Predict profit for a new startup |

---

## 📐 Key Concepts

**One-Hot Encoding** — Converts the categorical `State` column into binary columns so the model can process it.

**Dummy Variable Trap** — With 3 states, only 2 binary columns are needed. `drop_first=True` avoids perfect multicollinearity.

**Train/Test Split** — 80% of data trains the model; 20% tests it on unseen data to check generalization.

**Evaluation Metrics:**
| Metric | Meaning | Perfect Score |
|--------|---------|---------------|
| R² Score | % of variance explained by the model | 1.0 |
| MAE | Average absolute prediction error | 0.0 |
| MSE | Average squared error | 0.0 |
| RMSE | Error in same unit as target (dollars) | 0.0 |

---

## 🔮 Predicting a New Startup

```python
# Build input using actual column names from your dataset
new_startup = pd.DataFrame([{col: 0 for col in X.columns}])

new_startup['R&D Spend']       = 160000
new_startup['Administration']  = 130000
new_startup['Marketing Spend'] = 300000
new_startup['State_New York']  = 1   # set your target state to 1

predicted_profit = model.predict(new_startup)
print(f"Predicted Profit: ${predicted_profit[0]:,.2f}")
```

> ⚠️ Always run `print(X.columns.tolist())` first to see your exact encoded column names before predicting.


## 📦 Dependencies

| Package | Purpose |
|---------|---------|
| `pandas` | Data loading and manipulation |
| `numpy` | Numerical computations |
| `matplotlib` | Plotting |
| `seaborn` | Statistical visualizations |
| `scikit-learn` | ML model, splitting, metrics |
| `notebook` / `jupyterlab` | Running the notebook |

---

## 💡 Expected Results

- **R² Score:** ~0.93 (model explains ~93% of profit variance)
- **Top feature:** R&D Spend has the highest impact on profit
- **Business insight:** Prioritize investing in startups with high R&D budgets

---
