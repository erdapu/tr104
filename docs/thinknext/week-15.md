# Week 15 — Scikit-learn Introduction and Basic Classification

**Dates:** 14 April – 18 April 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Began the machine learning portion of the training curriculum with Scikit-learn, the most widely used machine learning library in the Python ecosystem and the toolkit on which the ChampionsHub Analytics project's predictive module would later be built.
- Studied the conceptual foundations of supervised machine learning, covering the distinction between supervised and unsupervised learning, the difference between classification and regression problems, the meaning of features and labels, and the role of training and testing data.
- Studied the standard Scikit-learn workflow that applies almost identically to every estimator in the library: split data into training and testing subsets, instantiate an estimator with hyperparameters, fit the estimator on the training data, predict on the testing data, and evaluate using one or more metrics.
- Installed Scikit-learn inside the existing virtual environment using `pip install scikit-learn` and verified the installation by importing it as the conventional alias `sklearn` and inspecting the version.
- Studied the bundled toy datasets that ship with Scikit-learn (Iris, Wine, Breast Cancer, Digits) and learned how to load them using the `sklearn.datasets` module, which returns Bunch objects containing the feature matrix, the target vector, the feature names, and the target class names.
- Practised the `train_test_split` function from `sklearn.model_selection` with various values of the `test_size`, `random_state`, and `stratify` parameters, and learned the practical importance of stratified splitting whenever the target variable has imbalanced classes.
- Worked with three foundational classification algorithms in sequence, namely Logistic Regression, K-Nearest Neighbors, and Decision Trees, using each on the Iris dataset to develop comfort with the standard fit-and-predict pattern.
- Studied the classification evaluation metrics including accuracy (`accuracy_score`), precision and recall (per class and aggregated), F1-score, the confusion matrix (`confusion_matrix`), and the comprehensive `classification_report` that combines all of these into a single tabular output.
- Practised the interpretation of confusion matrices, learning to identify which classes the model confuses with which others and to understand why accuracy alone can be misleading when class distributions are skewed.
- Explored basic preprocessing techniques including feature scaling using `StandardScaler` from `sklearn.preprocessing`, and observed how scaling is essential for distance-based algorithms like K-Nearest Neighbors but largely irrelevant for tree-based algorithms like Decision Trees.
- Worked with categorical feature encoding using `LabelEncoder` for ordinal-style labels and `OneHotEncoder` for nominal categorical features, and learned the practical scenarios in which each is appropriate.
- Solved a small assignment that loaded a public CSV classification dataset (a heart disease dataset), performed the full pipeline of train-test split, scaling, model fitting using all three algorithms learned this week, and produced a comparison table of their classification metrics.

---

## Technologies Used

- Scikit-learn — `train_test_split`, `LogisticRegression`, `KNeighborsClassifier`, `DecisionTreeClassifier`
- Scikit-learn — `StandardScaler`, `LabelEncoder`, `OneHotEncoder`
- Scikit-learn — `accuracy_score`, `confusion_matrix`, `classification_report`
- Pandas (data loading and preparation)
- NumPy (numerical operations supporting model input)
- Matplotlib and Seaborn (confusion matrix heatmaps)
- Jupyter Notebook for interactive experimentation
- Visual Studio Code with the Jupyter extension
- pip and `requirements.txt`
- Git and GitHub

---

## Learnings

- Realised that Scikit-learn's most valuable design choice is the consistent estimator interface (fit, predict, score) across every algorithm in the library, because this consistency means that swapping one algorithm for another typically requires changing only the import statement and the estimator instantiation, while the rest of the code remains unchanged.
- Understood the practical importance of separating training and testing data through `train_test_split`, because evaluating a model on the same data it was trained on produces optimistically biased metrics that do not reflect real-world performance on unseen data.
- Picked up the value of stratified splitting whenever the target variable has imbalanced classes, because a random split can accidentally concentrate the minority class in one subset, which both degrades training and makes evaluation unreliable.
- Learned that accuracy is one of the least informative metrics for imbalanced classification problems, because a model that predicts the majority class for every input can achieve high accuracy while being completely useless for the minority class that is usually the class of interest.
- Got first-hand experience of how feature scaling dramatically affects the performance of distance-based algorithms like K-Nearest Neighbors, because without scaling, features with larger numeric ranges dominate the distance calculation and effectively cancel out the contribution of smaller-range features.
- Realised that the choice of classification algorithm has both performance and interpretability consequences, because logistic regression coefficients and decision tree splits can be inspected directly, while ensemble methods provide better predictions at the cost of harder interpretability, which sets up the trade-off explored in the following week.
- Observed that the workflow of loading a dataset, splitting it, scaling it, fitting a model, and producing a classification report can be expressed in fewer than fifteen lines of Scikit-learn code, which makes prototyping a new classifier remarkably fast compared to the equivalent effort in other languages or ecosystems.
