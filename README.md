# Regression-5: Elastic Net Regression Assignment

A comprehensive Jupyter Notebook covering the theoretical foundations, hyperparameter tuning, preprocessing workflows, feature selection, and model serialization (`pickle`) for **Elastic Net Regression**.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `Regression_5_Elastic_Net_Assignment.ipynb` | Complete assignment notebook containing formatted Markdown questions (`Q1`–`Q9`), mathematical formulations, implementation snippets, and detailed explanations. |
| `README.md` | Project overview, topic summary, and usage instructions for this repository. |

---

## Questions Covered

1. **Elastic Net Regression Overview:** Mathematical formulation combining $L_1$ (Lasso) and $L_2$ (Ridge) penalties and how it compares to OLS, Ridge, and Lasso.
2. **Hyperparameter Optimization:** Selecting optimal `alpha` ($\alpha$) and `l1_ratio` ($\rho$) values using `ElasticNetCV` and `GridSearchCV` inside a scaling pipeline.
3. **Advantages & Disadvantages:** Handling multicollinearity, the grouping effect, high-dimensional datasets ($p > n$), shrinkage bias, and scaling sensitivity.
4. **Common Use Cases:** Applications in genomics, finance, NLP (TF-IDF), marketing attribution, and healthcare diagnostics.
5. **Coefficient Interpretation:** Interpreting signs, standardized magnitudes, exact zero weights, and shrinkage bias.
6. **Handling Missing Values:** Preventing data leakage with `SimpleImputer`, `KNNImputer`, and `IterativeImputer` inside `scikit-learn` pipelines.
7. **Feature Selection:** Using $L_1$ sparsity and `SelectFromModel` to extract informative predictors automatically.
8. **Model Serialization (`pickle`):** Saving and loading a trained `StandardScaler` + `ElasticNet` pipeline in binary mode (`wb` / `rb`).
9. **Purpose of Pickling in ML:** Persistence, avoiding retraining overhead, production API serving, and reproducible pipeline versioning.

---

## How to View or Run Locally

1. **Clone the repository:**

   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install required dependencies (optional, if running code snippets locally):**

   ```bash
   pip install jupyter numpy pandas scikit-learn
   ```

3. **Launch Jupyter Notebook:**

   ```bash
   jupyter notebook Regression_5_Elastic_Net_Assignment.ipynb
   ```
