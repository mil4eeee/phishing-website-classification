# Phishing Website Classification

This project compares several machine learning classification models for detecting phishing websites based on URL, domain, and security-related features.

## Models

The following models were trained and evaluated:

* Linear Discriminant Analysis
* Quadratic Discriminant Analysis
* Gaussian Naive Bayes
* Logistic Regression
* Support Vector Machine
* k-Nearest Neighbors
* Neural Network
* Random Forest

## Project Workflow

1. Data exploration and visualization
2. Train-test split
3. Feature scaling
4. Feature importance analysis
5. Principal Component Analysis
6. Model training and comparison
7. Evaluation using classification metrics

## Evaluation Metrics

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* ROC-AUC
* Average Precision
* Confusion Matrix

## Results

Random Forest achieved some of the best results:

* Accuracy: 0.974
* Precision: 0.970
* Recall: 0.985
* F1-score: 0.977

The Neural Network model achieved a very similar F1-score.

Random Forest was selected as the final model because it showed strong phishing detection performance and a low number of false-negative predictions.

## Feature Analysis

Random Forest feature importance was used to identify the most influential features. Important features were mainly related to:

* URL structure
* Domain properties
* Security indicators
* Website behavior

PCA was also used to visualize the data in two dimensions.

## Technologies

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/USERNAME/phishing-website-classification.git
```

2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Start Jupyter Notebook:

```bash
jupyter notebook
```

4. Open:

```text
phishing_website_classification.ipynb
```

## Conclusion

Machine learning models can successfully detect phishing websites using manually engineered features. However, the dataset is based on indicators associated with older phishing techniques. Future work could include newer features, updated datasets, and more advanced deep learning models.
