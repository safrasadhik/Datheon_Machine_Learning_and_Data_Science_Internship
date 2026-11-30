# Datheon_Machine_Learning_-_Data_Science_Internship


A collection of machine learning and data science projects completed as part of the Datheon Machine Learning & Data Science Internship. This repository demonstrates practical experience in data preprocessing, exploratory data analysis, predictive modelling, model evaluation, and natural language processing using Python.

## About the Internship

The internship focuses on applying machine learning techniques to real-world datasets through practical assignments. The projects cover both classification and regression problems, progressing from beginner-level benchmark models to more advanced predictive analytics and NLP applications.

## Assignments & Projects

### 1. Multi-Class Benchmark Classification Pipeline

**Difficulty:** Beginner
**Type:** Supervised Learning – Classification

Developed an end-to-end classification pipeline using the Iris dataset to classify observations into multiple categories.

**Key activities:**

- Loaded and explored the dataset using Pandas.
- Performed exploratory data analysis and pairplot visualizations.
- Applied feature scaling using `StandardScaler`.
- Split the dataset into training and testing sets.
- Trained Logistic Regression and Decision Tree classifiers.
- Evaluated models using accuracy, precision, recall, and F1-score.
- Visualized model performance using a confusion matrix.

**Technologies:** Python, Pandas, Scikit-Learn, Seaborn, Matplotlib

### 2. Real Estate Housing Price Prediction

**Difficulty:** Beginner
**Type:** Supervised Learning – Regression

Built regression models to predict median housing prices using the California Housing dataset.

**Key activities:**

- Conducted exploratory data analysis.
- Handled missing values and prepared numerical and categorical features.
- Applied feature scaling and preprocessing.
- Implemented Linear Regression, Ridge Regression, and Lasso Regression.
- Used GridSearchCV for hyperparameter tuning.
- Compared models using RMSE, MAE, and R².
- Analysed prediction errors and residual distributions.

**Technologies:** Python, Pandas, NumPy, Scikit-Learn, GridSearchCV, Matplotlib, Seaborn

### 3. Predictive Customer Churn Classifier

**Difficulty:** Intermediate
**Type:** Supervised Learning – Classification

Developed a predictive classification model to identify customers who may discontinue a telecommunications service.

**Key activities:**

- Explored and cleaned the Telco Customer Churn dataset.
- Processed numerical and categorical variables.
- Applied encoding techniques to prepare features.
- Addressed class imbalance using suitable balancing techniques or class weighting.
- Implemented ensemble classification models, including Random Forest and XGBoost.
- Evaluated model performance using ROC-AUC, confusion matrices, and classification metrics.
- Examined feature importance to identify factors associated with customer churn.

**Technologies:** Python, Pandas, NumPy, Scikit-Learn, Random Forest, XGBoost, Imbalanced-Learn, Matplotlib, Seaborn

### 4. NLP Sentiment Classification on Customer Reviews

**Difficulty:** Intermediate
**Type:** Natural Language Processing – Text Classification

Created a text classification pipeline to identify positive and negative sentiment in customer reviews.

**Key activities:**

- Loaded and explored the customer review dataset.
- Cleaned text by removing unnecessary characters, punctuation, and HTML tags.
- Applied text preprocessing techniques such as lowercasing and stopword removal.
- Converted textual data into numerical representations using TF-IDF.
- Trained Multinomial Naive Bayes and Logistic Regression classifiers.
- Evaluated classification performance using accuracy and other relevant metrics.
- Developed a `predict_sentiment()` function to test custom text input.

**Technologies:** Python, Pandas, NLTK, Scikit-Learn, TF-IDF, Naive Bayes, Logistic Regression

## Technologies & Tools

| Category                | Technologies                                                            |
| ----------------------- | ----------------------------------------------------------------------- |
| Programming Language    | Python                                                                  |
| Development Environment | Jupyter Notebook                                                        |
| Data Manipulation       | Pandas, NumPy                                                           |
| Data Visualization      | Matplotlib, Seaborn                                                     |
| Machine Learning        | Scikit-Learn                                                            |
| Regression              | Linear, Ridge, Lasso                                                    |
| Classification          | Logistic Regression, Decision Tree, Random Forest, XGBoost, Naive Bayes |
| NLP                     | TF-IDF, NLTK                                                            |
| Model Evaluation        | Confusion Matrix, ROC-AUC, RMSE, MAE, R², F1-score                      |
| Model Optimization      | GridSearchCV                                                            |

## Repository Structure

```text
Datheon_Machine_Learning_-_Data_Science_Internship/
│
├── Multi-Class Benchmark Classification Pipeline/
│   ├── Multi_Class_Classification.ipynb
│   └── iris.csv
│
├── Real Estate Housing Price Prediction/
│   ├── California_Housing_Ridge_Lasso.ipynb
│   └── housing.csv
│
├── Predictive Customer Churn Classifier/
│   ├── Telco_Churn_Classifier.ipynb
│   └── Telco-Customer-Churn.csv
│
├── NLP Sentiment Classification on Customer Reviews/
│   ├── sentiment_classification_tfidf.ipynb
│   └── sentiment_reviews.csv
│
└── README.md
└── .gitignore


```



## Learning Outcomes

Through these assignments, I gained practical experience in:

- Understanding and applying supervised machine learning algorithms.
- Preparing datasets through data cleaning, feature engineering, encoding, and normalization.
- Performing exploratory data analysis and interpreting visualizations.
- Developing classification and regression models.
- Evaluating and comparing model performance using appropriate metrics.
- Applying hyperparameter tuning and model optimization techniques.
- Understanding class imbalance and predictive modelling challenges.
- Processing textual data and building NLP classification pipelines.
- Communicating analytical findings through visualizations and Jupyter Notebooks.

## Author

**Safra Sadhik**
BSc (Hons) Data Science Student

- GitHub: [@safrasadhik](https://github.com/safrasadhik)

---

*This repository documents my practical learning journey in machine learning and data science as part of the Datheon internship programme.*
