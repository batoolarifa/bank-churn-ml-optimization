
# Task 3: Model Optimization and Evaluation

## **Introduction**

Improving model performance is critical for making accurate predictions and supporting data-driven decisions. This task focuses on **optimizing and systematically evaluating multiple machine learning models** to predict customer churn.

> The analysis explores **hyperparameter tuning, model comparison, and metric-based evaluation** to select the most effective predictive model.

Multiple algorithms, including **Logistic Regression, Random Forest, XGBoost, and CatBoost**, are trained, tuned, and compared. The final outcome is a **well-optimized model** ready for deployment or further integration.


## **Problem Statement**

Banks face challenges in retaining customers. Accurately predicting churn allows for **targeted retention strategies and improved business outcomes**.

* **Goal:** Determine which model and hyperparameters achieve the **highest predictive performance** for customer churn, based on demographic, financial, and account activity data.


## **Objectives**

* Train at least three machine learning models: Logistic Regression, Random Forest, XGBoost/CatBoost.
* Apply hyperparameter tuning using **GridSearchCV** or **RandomizedSearchCV**.
* Evaluate models using **Accuracy, Precision, Recall, F1-Score, and ROC-AUC**.
* Compare model performance in a **table or chart**.
* Select the **best-performing model** and justify the choice.


## **Dataset Overview**

The dataset is the same as used in Task 1 and contains **10,000 bank customers**:

* **Demographics:** Age, Gender, Geography
* **Financials:** CreditScore, Balance, EstimatedSalary, NumOfProducts
* **Account Activity:** Tenure, IsActiveMember, HasCrCard
* **Target variable:** `Exited` → 1 = churned, 0 = retained


## **Project Workflow**

1. **Data Loading and Preprocessing**

   * Load dataset and inspect structure.
   * Encode categorical variables and scale numerical features.
   * Split data into training and testing sets.

2. **Exploratory Data Analysis (EDA)**

   * Visualize distributions and relationships of features.
   * Identify patterns related to customer churn.

3. **Model Training and Hyperparameter Tuning**

   * Train Logistic Regression, Random Forest, XGBoost, Gradient Boosting, and CatBoost.
   * Optimize hyperparameters using **RandomizedSearchCV** to improve F1-Score.

4. **Model Evaluation**

   * Calculate **Accuracy, Precision, Recall, F1-Score, ROC-AUC**.
   * Compare model performance using a **summary table or chart**.

5. **Model Selection and Justification**

   * Identify the **best-performing model**.
   * Provide reasons for selection based on metrics and business relevance.


## **Results Summary**

|  Model               |   Accuracy |   Precision |   Recall |   F1-Score |   ROC-AUC |
| :--------------------|-----------:|------------:|---------:|-----------:|----------:|
|  CatBoost            |     0.8745 |    0.809524 | 0.501229 |   0.61912  |  0.870118 |
|  Gradient Boosting   |     0.8675 |    0.784    | 0.481572 |   0.596651 |  0.866344 |
|  XGBoost             |     0.8585 |    0.721429 | 0.496314 |   0.588064 |  0.84956  |
|  Random Forest       |     0.867  |    0.8      | 0.461916 |   0.58567  |  0.858884 |
|  Logistic Regression |     0.808  |    0.589147 | 0.186732 |   0.283582 |  0.774786 |


*CatBoost outperformed all other models, including Gradient Boosting from Task 1.*


## **Conclusion & Insights**

* **Best Model Selected:** **CatBoost**
* **Reason for Selection:** Provides the best balance between **precision and recall**, improving F1-Score over Gradient Boosting from Task 1, making it the most reliable for identifying at-risk customers.
* **Top Predictors:** Age, Balance, Number of Products

**Business Takeaways:**

* Focus retention efforts on older, high-balance customers with multiple products.
* Strengthen engagement for inactive members.
* Target marketing campaigns on regions with higher churn.
* Deploy CatBoost to proactively identify and retain at-risk customers.


