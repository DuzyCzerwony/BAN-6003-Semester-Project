# Delivery Punctuality and Customer Review Scores in Olist E-Commerce

**David Perry**  
**BAN 6003 – Data Management and Analytics Integration**  
**Final Project – Option 2 | December 2026**

## Project Overview

This project examined the relationship between delivery punctuality and customer review scores in the Olist e-commerce marketplace. It also explored whether geographic distance and information available at purchase time could help identify orders at risk of late delivery.

The project followed the complete data-to-insight workflow, including data profiling, cleaning, transformation, integration, SQL validation, analytical base table (ABT) construction, modeling, interpretation and business recommendations.

## Final Notebook

[Open the final project notebook](notebooks/perry_david_olist_final_project.ipynb)

The notebook contains the full report, Python and SQL code, saved analytical outputs, limitations, recommendations and AI Use Disclosure.

## Business Questions

- **Primary:** Is late delivery associated with lower customer review scores in the curated Olist orders?
- **Supplemental:** Is greater seller-to-customer geographic distance associated with a higher likelihood of late delivery, and can purchase-time information help identify orders at risk?

The intended users are operations, logistics, seller-performance and customer-experience managers.

## Data Sources and Preparation

The nine source CSV files came from the [instructor-provided Olist project repository](https://github.com/tianhaiz/ban6003-project-option-2-olist-template/tree/main/data). These files represent a curated subset of the Olist data rather than the full public dataset. See [data/README.md](data/README.md) for source-table descriptions and join guidance.

I examined missing values, duplicate identifiers, data types and unusual values. I standardized ZIP-code prefixes and aggregated item, payment and review records by order before integrating the tables. I also calculated estimated seller-to-customer geographic distances using ZIP-based coordinates.

The final ABT contained 25,000 unique orders and 39 columns, with one row per order. DuckDB SQL queries were used to validate the preliminary and final ABTs against pandas results. The final data dictionary documented every ABT column.

## Analytical Methods and Key Findings

The primary analysis used descriptive statistics and simple and multiple linear regression to examine historical associations with customer review scores. The supplemental analysis used logistic regression and decision trees, including class-weighted alternatives and classification-threshold comparisons.

| Measure | Result |
| --- | ---: |
| Orders with known delivery outcomes and review scores | 24,050 |
| Average review score – on-time orders | 4.31 / 5 |
| Average review score – late orders | 2.55 / 5 |
| Multiple regression observations | 23,913 |
| Multiple regression late-delivery coefficient | −1.79 |
| Multiple regression R-squared (in-sample) | 16.62% |
| Selected decision tree threshold | 0.10 |
| Selected decision tree test recall | 25.79% |
| Selected decision tree test precision | 13.61% |
| Selected decision tree test ROC AUC | 0.5883 |

Late delivery was associated with lower customer review scores, but the historical analysis does not establish causation. The selected decision tree identified 98 of 380 late orders in a held-out test sample of 4,817 orders. Its predictive performance was limited, and the model is not ready for operational use.

## Business Recommendations

1. Monitor delivery punctuality and customer satisfaction together.
2. Investigate delivery commitments and geographic fulfillment patterns before making logistics decisions.
3. Evaluate early-warning models using more recent orders, realistic review capacity and intervention costs before considering a human-reviewed pilot.

## Repository Organization

| Location | Description |
| --- | --- |
| `README.md` | Project overview and execution instructions |
| `requirements.txt` | Python environment dependencies |
| `data/` | Nine original source CSV files and data documentation |
| `notebooks/` | Final Jupyter notebook |
| `outputs/` | Final ABT, data dictionary and supporting analytical results |
| `reports/` | Optional HTML report, if exported |

### Output Files

| File in `outputs/` | Description |
| --- | --- |
| `olist_final_abt.csv` | Final order-level ABT (25,000 rows, 39 columns) |
| `olist_data_dictionary.csv` | Documentation of all 39 final ABT columns |
| `olist_preliminary_abt.csv` | Preliminary ABT before geographic distance enhancement |
| `olist_review_score_summary.csv` | Review-score descriptive statistics |
| `olist_regression_coefficients.csv` | Multiple regression coefficients |
| `olist_regression_comparison.csv` | Simple and multiple regression comparison |
| `olist_classification_comparison.csv` | Original classification benchmark results |
| `olist_tree_feature_importance.csv` | Original decision tree feature importance |
| `olist_classification_validation.csv` | Expanded model and threshold validation results |
| `olist_classification_experiment.csv` | Selected model and majority baseline test results |
| `olist_selected_confusion_matrix.png` | Selected decision tree test confusion matrix |

## Reproducing the Analysis

The notebook uses Python, pandas, NumPy, scikit-learn, Matplotlib and DuckDB. SQL validation runs locally through DuckDB; no hosted database or database credentials are needed.

1. Clone or download this repository and open its root folder in VS Code or a suitable Jupyter environment.
2. Install the dependencies in your active Python environment:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Open `notebooks/perry_david_olist_final_project.ipynb` and select the Python kernel associated with that environment.
4. Use **Restart & Run All** to execute the notebook from top to bottom, then save it with its outputs.
5. Review the generated files in `outputs/`. The notebook includes checks of the ABT, data dictionary and exported results.

The software versions used for the saved execution are recorded in Section 12 of the notebook. The notebook uses relative paths and expects the original source files in `data/`.

## Limitations and Responsible Use

The data are a curated historical sample. Missing values and complete-case exclusions may introduce selection bias, and ZIP-based distances are estimates rather than actual shipping routes. The regression results are explanatory and in-sample, while the classification results require further validation on more recent orders. The findings should support human decision-making rather than automated penalties or service restrictions.

## AI Use Disclosure

I used ChatGPT as a supplemental learning and development resource. The full disclosure, including the specific assistance received and my responsibility for the final work, is provided in the last Markdown cell of the final notebook.
