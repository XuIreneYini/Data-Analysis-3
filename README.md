# Airbnb Pricing Model: Data Analysis 3

This project establishes a robust pricing model for a chain of Airbnb listings. The workflow covers the entire data science pipeline—from raw data wrangling and feature engineering to building predictive models and testing their validity across different time periods and locations.

## 📂 Project Structure

The repository is organized to ensure a modular and reproducible workflow:

```text
DATA-ANALYSIS-3/
├── code/
│   ├── Introduction & Data Clean.ipynb   # Data wrangling & feature engineering
│   └── Modeling & Validity Check.ipynb   # Model building & validity testing
├── data/
│   ├── src/                              # Original datasets (Clark and Austin)
│   └── cleaned/                          # Processed CSVs ready for modeling
├── README.md
└── requirements.txt                      # Python environment dependencies
```

## 🚀 Reproduction Steps

To replicate the findings of this study, follow these steps in order:

## 1. Environment Setup
Ensure you have **Python 3.x** installed. Clone the repository and install the required dependencies using the `requirements.txt` file:

```bash
pip install -r requirements.txt
```

## 2. Data Wrangling & Feature Engineering
Open and run `code/Introduction & Data Clean.ipynb`.

- **Input:** Raw CSV files located in `data/src/` (e.g., `clark_2025_q2.csv`).
- **Process:**
  - **Variable Selection:** Identifies key drivers such as capacity (`accommodates`), quality (`review_scores`), and activity (`last_review`).
  - **Engineering:**
    - Performs log-transformation of prices.
    - Parses complex amenities strings into dummy variables.
    - Handles missing values through logical imputation.
  - **Consistency:** Aligns feature columns across training, temporal, and spatial datasets to ensure model compatibility.
- **Output:** Saves processed datasets to `data/cleaned/`.

## 3. Model Building & Validity Testing

This section focuses on constructing predictive models, comparing their performance, and evaluating their external validity across different datasets.

### 3.1 Model Training

We implement five widely used predictive models using the notebook `code/Modeling & Validity Check.ipynb`:

- **Ordinary Least Squares (OLS)**
- **LASSO Regression**
- **Random Forest**
- **XGBoost**
- **LightGBM**

All models are trained on the baseline dataset using the same feature set to ensure comparability.

---

### 3.2 Model Horserace Comparison

To evaluate and compare model performance, we conduct a horserace analysis based on the following criteria:

- **Prediction Accuracy**
  - Root Mean Squared Error (RMSE)
  - Mean Absolute Error (MAE)
- **Computational Efficiency**
  - Model training time

The results are summarized in a model performance table, highlighting trade-offs between accuracy and efficiency across different modeling approaches.

---

### 3.3 Validity and Generalization Tests

To assess the robustness and external validity of the trained models, we perform out-of-sample tests on two additional datasets:

- **Dataset A**: Data from a later time period  
  - Tests temporal generalization
- **Dataset B**: Data from a different city  
  - Tests spatial generalization

Each model trained on the baseline dataset is directly applied to these datasets without retraining.

---

### 3.4 Outputs

This modeling exercise produces the following outputs:

- **Model performance tables** comparing RMSE, MAE, and training time
- **Robustness visualizations**, including:
  - Prediction error comparisons across datasets
  - Performance stability plots for temporal and spatial validity

These results provide a comprehensive evaluation of both in-sample performance and out-of-sample generalization ability.

## 📊 Summary of Findings

- **Top Performers**  
  Random Forest and LightGBM consistently delivered the highest predictive accuracy, with RMSE approx 0.41.

- **Stability**  
  The models demonstrated strong temporal stability, maintaining high accuracy when evaluated on data from subsequent quarters.

- **Generalization**  
  Predictive performance declined significantly when models were transferred to a different city (Austin), indicating the **hyper-local nature of real estate pricing**.

- **Key Drivers**  
  Feature importance analysis identified the following variables as the most influential:
  - **Listing capacity (`accommodates`)**
  - **Recent activity (`days_since_last_review`)**



