

# Logistic Regression: Mathematical Foundations, Working Principles and Practical Implementation

## 1. Introduction

Logistic Regression is a supervised machine learning algorithm primarily used for classification problems.

Despite having the word *Regression* in its name, its typical purpose is to classify observations into categories.

Examples:

- Predict whether an email is spam or not spam.
- Predict whether a customer will purchase a product.
- Predict whether a transaction is fraudulent.
- Predict whether a patient belongs to a particular diagnostic class.
- Predict whether a student is likely to pass or fail.

### Linear Regression vs Logistic Regression

| Property | Linear Regression | Logistic Regression |
|---|---|---|
| Main purpose | Regression | Classification |
| Output | Continuous numerical value | Class probability |
| Typical target | Price, salary, temperature | Yes/No, spam/not spam |
| Output range | Unbounded | 0 to 1 probability |
| Common loss | Mean Squared Error | Log Loss |

**Core idea:** Logistic Regression estimates the probability of an observation belonging to a class and uses a decision rule to assign a predicted class.

---

## 2. Understanding the Classification Problem

Consider an email filtering system.

The model receives information about an email:

- Number of suspicious links.
- Number of promotional words.
- Sender reputation.
- Email length.
- Number of attachments.

The target is:

- `0` = Not spam.
- `1` = Spam.

The model learns patterns from labelled training examples.

Unlike ordinary Linear Regression, the final prediction is not simply an unrestricted numerical value.

We want a probability:

\[
0\leq P(y=1|X)\leq1
\]

For example:

```text
Predicted probability of spam = 0.92
```

This means the model estimates a 92% probability of the email belonging to the spam class, given its input features and the fitted model.

It does not mean the model is 92% accurate overall.

---

## 3. Why Not Use Linear Regression for Classification?

Suppose we use Linear Regression to predict whether an email is spam.

We encode:

- Spam = 1.
- Not spam = 0.

A linear model might produce:

```text
-0.25
0.35
0.78
1.20
```

These values are not all valid probabilities.

Probability must remain between 0 and 1.

A model designed for classification should produce outputs with a suitable probability interpretation.

This is where the Logistic Function becomes useful.

---

## 4. The Sigmoid Function

The sigmoid function converts any real-valued input into a number between 0 and 1.

\[
\sigma(z)=\frac{1}{1+e^{-z}}
\]

Where:

- \(z\) is the model's linear score.
- \(e\) is Euler's number.
- \(\sigma(z)\) is the resulting probability.

The output approaches 0 for very negative inputs and approaches 1 for very positive inputs.

### Understanding the output

| Input \(z\) | Approximate sigmoid output |
|---:|---:|
| -4 | 0.018 |
| -2 | 0.119 |
| -1 | 0.269 |
| 0 | 0.500 |
| 1 | 0.731 |
| 2 | 0.881 |
| 4 | 0.982 |

The sigmoid function is smooth and maps the entire real number line to values strictly between 0 and 1.

### Example

Suppose:

\[
z=2
\]

Then:

\[
\sigma(2)=\frac{1}{1+e^{-2}}
\]

\[
\sigma(2)\approx0.881
\]

The model estimates an 88.1% probability of the positive class.

---

## 5. How Logistic Regression Works Mathematically

Logistic Regression first calculates a linear combination of input features.

\[
z=b_0+b_1x_1+b_2x_2+\cdots+b_nx_n
\]

Then it applies the sigmoid function:

\[
P(y=1|X)=\sigma(z)
\]

Combining both:

\[
P(y=1|X)=
\frac{1}{1+e^{-(b_0+b_1x_1+\cdots+b_nx_n)}}
\]

Where:

- \(x_1,x_2,\ldots,x_n\) are input features.
- \(b_0\) is the intercept.
- \(b_1,b_2,\ldots,b_n\) are learned coefficients.

### Example

Suppose an email classification model uses the following simplified equation:

\[
z=-3+1.5x
\]

Where \(x\) represents a numerical spam-indicator feature.

If:

\[
x=2
\]

Then:

\[
z=-3+1.5(2)=0
\]

Applying sigmoid:

\[
P(y=1|X)=0.5
\]

The estimated probability of spam is 50%.

---

## 6. Understanding the Decision Threshold

A probability is not automatically a final class prediction.

A decision threshold converts the probability into a predicted class.

A common default threshold is 0.5.

```python
if probability >= 0.5:
    prediction = 1
else:
    prediction = 0
```

Example:

| Predicted probability | Threshold | Predicted class |
|---:|---:|---|
| 0.92 | 0.50 | 1 |
| 0.74 | 0.50 | 1 |
| 0.48 | 0.50 | 0 |
| 0.15 | 0.50 | 0 |

The threshold can be adjusted depending on the cost of different classification errors.

### Why change the threshold?

Consider a fraud detection system.

Missing a fraudulent transaction may be more expensive than temporarily flagging a legitimate transaction.

A lower threshold may identify more potential fraud cases, but it can also increase false alarms.

The appropriate threshold depends on the application and business requirements.

---

## 7. Understanding Log-Odds

Logistic Regression is linear in the log-odds of the positive class.

First, define the odds:

\[
Odds=\frac{p}{1-p}
\]

Where \(p\) is the probability of the positive class.

Then take the natural logarithm:

\[
LogOdds=\ln\left(\frac{p}{1-p}\right)
\]

This is also called the logit function.

The Logistic Regression equation becomes:

\[
\ln\left(\frac{p}{1-p}\right)
=b_0+b_1x_1+\cdots+b_nx_n
\]

### Interpreting coefficients

A coefficient describes the change in log-odds associated with a one-unit increase in its feature, holding the other included features constant.

Exponentiating a coefficient gives an odds ratio:

\[
OddsRatio=e^{b_i}
\]

For example:

\[
b_i=0.5
\]

\[
e^{0.5}\approx1.649
\]

The odds are multiplied by approximately 1.649 for a one-unit increase in that feature, holding other features constant.

This does not mean the probability increases by 64.9 percentage points.

Odds and probability are different quantities.

---

## 8. How Does Logistic Regression Learn?

The model needs to find coefficient values that produce useful probability estimates.

It commonly uses Maximum Likelihood Estimation (MLE).

The objective is to find parameters that make the observed training labels likely under the predicted probabilities.

### Binary Cross-Entropy Loss

A commonly used loss function is Binary Cross-Entropy, also called Log Loss.

\[
L=-\frac{1}{n}\sum_{i=1}^{n}
[y_i\ln(p_i)+(1-y_i)\ln(1-p_i)]
\]

Where:

- \(n\) is the number of observations.
- \(y_i\) is the actual binary label.
- \(p_i\) is the predicted probability of class 1.

### Why use Log Loss?

Consider two cases where the actual class is 1:

| Predicted probability | Interpretation |
|---:|---|
| 0.95 | Strongly supports the correct class |
| 0.10 | Strongly supports the wrong class |

Log Loss penalises confident incorrect predictions heavily.

This encourages the model to produce probability estimates that fit the observed labels.

### Optimisation

The coefficients can be learned through numerical optimisation methods.

Gradient-based optimisation is commonly used.

Regularisation may also be added to reduce overfitting.

---

## 9. Types of Logistic Regression

### 9.1 Binary Logistic Regression

Used when there are exactly two classes.

Examples:

- Spam / Not spam.
- Fraud / Legitimate.
- Pass / Fail.
- Purchase / No purchase.

### 9.2 Multinomial Logistic Regression

Used when there are more than two classes without an inherent ordering.

Examples:

- Predicting a product category.
- Classifying an image as a car, bus or bicycle.
- Categorising customer support requests.

A common formulation uses the Softmax function:

\[
P(y=k|X)=
\frac{e^{z_k}}{\sum_{j=1}^{K}e^{z_j}}
\]

Where \(K\) is the number of classes.

### 9.3 Ordinal Logistic Regression

Used when classes have a meaningful order.

Examples:

- Low, Medium, High.
- Poor, Average, Good, Excellent.
- Customer satisfaction ratings.

Ordinal Logistic Regression uses methods that account for the ordering of categories.

It is not simply identical to ordinary binary Logistic Regression.

---

## 10. Important Evaluation Metrics

Accuracy alone is not enough for many classification problems.

### Confusion Matrix

A confusion matrix compares predicted classes against actual classes.

| | Predicted Positive | Predicted Negative |
|---|---:|---:|
| Actual Positive | True Positive (TP) | False Negative (FN) |
| Actual Negative | False Positive (FP) | True Negative (TN) |

Understanding these four values is essential.

- True Positive: correctly predicted positive.
- True Negative: correctly predicted negative.
- False Positive: incorrectly predicted positive.
- False Negative: incorrectly predicted negative.

### Accuracy

\[
Accuracy=\frac{TP+TN}{TP+TN+FP+FN}
\]

Measures the proportion of correct predictions.

### Precision

\[
Precision=\frac{TP}{TP+FP}
\]

Answers:

Of all observations predicted positive, how many were actually positive?

### Recall

\[
Recall=\frac{TP}{TP+FN}
\]

Answers:

Of all actual positive observations, how many did the model identify?

### F1 Score

\[
F1=2\times\frac{Precision\times Recall}{Precision+Recall}
\]

Combines precision and recall through their harmonic mean.

### ROC-AUC

The Receiver Operating Characteristic curve examines the relationship between the true positive rate and false positive rate across different thresholds.

AUC measures the area under that curve.

A higher ROC-AUC generally indicates stronger ranking ability between positive and negative examples.

However, for heavily imbalanced datasets, Precision-Recall curves and PR-AUC may provide more useful insight.

---

## 11. Practical Implementation Using Python

We will build a simple binary classification model using Scikit-Learn.

### Example: Customer Purchase Prediction

Objective:

Predict whether a customer will purchase a product based on:

- Time spent on the website.
- Number of pages visited.
- Number of previous purchases.

The following dataset is illustrative and intentionally small.

```python
import pandas as pd

from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import (
    accuracy_score,
    precision_score,
    recall_score,
    f1_score,
    confusion_matrix,
    classification_report
)

data = {
    "time_spent": [
        2, 4, 5, 8, 10, 12, 15, 18,
        20, 22, 25, 28, 30, 32, 35, 40
    ],

    "pages_visited": [
        1, 2, 2, 3, 4, 4, 5, 6,
        6, 7, 8, 8, 9, 10, 10, 12
    ],

    "previous_purchases": [
        0, 0, 0, 0, 1, 0, 1, 1,
        1, 1, 2, 1, 2, 2, 3, 3
    ],

    "purchase": [
        0, 0, 0, 0, 0, 0, 0, 0,
        1, 0, 1, 1, 1, 1, 1, 1
    ]
}

df = pd.DataFrame(data)

X = df[
    ["time_spent", "pages_visited", "previous_purchases"]
]

y = df["purchase"]

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.25,
    random_state=42,
    stratify=y
)

model = LogisticRegression(max_iter=1000)

model.fit(X_train, y_train)

predictions = model.predict(X_test)

probabilities = model.predict_proba(X_test)[:, 1]

print("Accuracy:", accuracy_score(y_test, predictions))

print("Precision:", precision_score(y_test, predictions))

print("Recall:", recall_score(y_test, predictions))

print("F1 Score:", f1_score(y_test, predictions))

print("Confusion Matrix:")
print(confusion_matrix(y_test, predictions))

print("Classification Report:")
print(classification_report(y_test, predictions))
```

### Understanding the output

`predict()` returns the predicted class.

`predict_proba()` returns estimated probabilities for each class.

For binary classification:

```python
probabilities = model.predict_proba(X_test)[:, 1]
```

This extracts the estimated probability of class 1.

The model can then use a different threshold:

```python
custom_predictions = (
    probabilities >= 0.35
).astype(int)
```

A threshold of 0.35 may increase recall, but the actual effect must be measured on validation data.

---

## 12. Improving the Model with Feature Scaling

Logistic Regression can be sensitive to feature scales during optimisation.

Standardisation transforms numerical features using:

\[
z=\frac{x-\mu}{\sigma}
\]

Where:

- \(x\) is the original value.
- \(\mu\) is the training mean.
- \(\sigma\) is the training standard deviation.

A Scikit-Learn pipeline keeps preprocessing and model training together.

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

pipeline = Pipeline([
    ("scaler", StandardScaler()),
    ("model", LogisticRegression(
        max_iter=1000,
        C=1.0
    ))
])

pipeline.fit(X_train, y_train)

predictions = pipeline.predict(X_test)
```

### Understanding C

`C` controls the inverse of regularisation strength in Scikit-Learn's Logistic Regression.

- Smaller C: stronger regularisation.
- Larger C: weaker regularisation.

Regularisation helps prevent unnecessarily large coefficients and can improve generalisation.

---

## 13. Regularisation in Logistic Regression

Regularisation discourages overly complex models.

### L1 Regularisation

Also known as Lasso-style regularisation.

It can push some coefficients to exactly zero, which can help produce a sparse model.

### L2 Regularisation

Also known as Ridge-style regularisation.

It penalises large coefficient values and generally shrinks coefficients toward zero.

### Elastic Net

Combines L1 and L2 penalties.

It can be useful when feature selection and coefficient shrinkage are both desirable.

Regularisation strength should be selected using validation or cross-validation rather than guessing.

---

## 14. Common Problems and Limitations

### 14.1 Nonlinear Decision Boundaries

Standard Logistic Regression creates a linear decision boundary in the supplied feature space.

If the actual relationship is highly nonlinear, it may not perform well.

Possible approaches:

- Polynomial feature engineering.
- Interaction features.
- Kernel-based methods.
- Decision Trees.
- Random Forests.

### 14.2 Multicollinearity

Highly correlated features can make coefficient estimates unstable.

Investigate redundant variables and consider regularisation.

### 14.3 Class Imbalance

Suppose a fraud dataset contains:

- 99% legitimate transactions.
- 1% fraudulent transactions.

A model predicting every transaction as legitimate could achieve 99% accuracy while detecting no fraud.

Possible approaches:

- Class weighting.
- Resampling.
- Threshold adjustment.
- Precision, recall and PR-AUC evaluation.

### 14.4 Missing Values

Logistic Regression generally requires missing values to be handled before fitting.

Use suitable imputation methods within a pipeline to avoid data leakage.

### 14.5 Outliers and Influential Observations

Extreme feature values can influence the fitted relationship.

Investigate unusual records and check whether they represent real observations or data errors.

### 14.6 Probability Calibration

A model may rank observations correctly without producing well-calibrated probabilities.

Calibration asks whether observations predicted with a probability of 0.8 are positive approximately 80% of the time across suitable groups of predictions.

Calibration is especially important when predicted probabilities influence business or operational decisions.

---

## 15. Real-World Applications

| Industry | Application | Example |
|---|---|---|
| Banking | Credit risk classification | Predicting default risk categories |
| E-commerce | Customer behaviour | Predicting purchase probability |
| Cybersecurity | Fraud detection | Flagging suspicious transactions |
| Healthcare | Classification support | Predicting a defined diagnostic class |
| Education | Student analytics | Identifying students at risk of failing |
| Marketing | Campaign analysis | Predicting customer response |
| Technology | Email filtering | Spam detection |
| Insurance | Risk analysis | Predicting claim occurrence |

**Important:** In high-stakes domains such as healthcare, credit and insurance, a model's predictions require appropriate validation, fairness checks, oversight and domain-specific safeguards.

---

## 16. Linear Regression vs Logistic Regression: Final Comparison

| Feature | Linear Regression | Logistic Regression |
|---|---|---|
| Problem type | Regression | Classification |
| Prediction | Continuous value | Class probability |
| Core function | Linear equation | Sigmoid or Softmax |
| Typical loss | MSE | Cross-entropy |
| Output constraints | No fixed range | Probability between 0 and 1 per binary class |
| Evaluation | MAE, MSE, RMSE, R² | Precision, Recall, F1, ROC-AUC |
| Example | Predicting salary | Predicting purchase |

---

## 17. Practical Exercises

### Exercise 1: Understand the Sigmoid

Calculate the sigmoid output for:

1. z = -2
2. z = 0
3. z = 1
4. z = 3

Explain how the probability changes as z increases.

### Exercise 2: Classification Threshold

A model produces the following probabilities:

```python
[0.12, 0.28, 0.42, 0.61, 0.79, 0.95]
```

Tasks:

1. Predict classes using threshold 0.5.
2. Predict classes using threshold 0.3.
3. Explain which threshold is more likely to identify additional positive cases.
4. Explain the potential trade-off.

### Exercise 3: Confusion Matrix

A model produces:

- TP = 80
- TN = 100
- FP = 20
- FN = 10

Calculate:

1. Accuracy.
2. Precision.
3. Recall.
4. F1 Score.

### Exercise 4: Build a Project

Build a Logistic Regression project using one of the following:

- Customer purchase prediction.
- Email spam classification.
- Student pass/fail prediction.
- Loan default classification.
- Fraud detection.

Your project must include:

1. Dataset exploration.
2. Missing-value handling.
3. Feature encoding where required.
4. Train-test split.
5. Feature scaling where appropriate.
6. Model training.
7. Probability predictions.
8. Confusion matrix.
9. Precision, recall and F1 score.
10. Threshold analysis.
11. Model limitations.

---

## 18. Knowledge Check

1. Why is Logistic Regression used for classification despite its name?
2. What problem does the sigmoid function solve?
3. What is the difference between probability and predicted class?
4. What does a coefficient represent in Logistic Regression?
5. Why is log loss useful?
6. What is the difference between precision and recall?
7. Why can accuracy be misleading in an imbalanced dataset?
8. What is the purpose of regularisation?
9. Why is a threshold of 0.5 not always ideal?
10. What is the difference between binary and multinomial Logistic Regression?

---

## 19. Final Engineering Perspective

Logistic Regression is one of the most important foundations of supervised classification.

It introduces concepts that remain useful across modern machine learning:

- Probability estimation.
- Classification.
- Sigmoid and Softmax functions.
- Log-odds.
- Maximum Likelihood Estimation.
- Cross-entropy loss.
- Decision thresholds.
- Confusion matrices.
- Precision and recall.
- Regularisation.
- Probability calibration.

Understanding these ideas makes it easier to study more complex classification algorithms such as:

- K-Nearest Neighbors.
- Decision Trees.
- Support Vector Machines.
- Naive Bayes.
- Random Forest.
- Gradient Boosting.
- XGBoost.

**The real objective is not simply to predict a class. It is to understand the confidence, limitations, errors and consequences of that prediction.**

