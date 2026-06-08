# Week 17 — Feature Engineering, Evaluation, and Hyperparameter Tuning

**Dates:** 28 April – 2 May 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Continued the machine learning portion of the training curriculum with the topics that transform a basic working model into a well-tuned one, namely systematic feature engineering, robust evaluation through cross-validation, and hyperparameter tuning through grid search and randomised search.
- Studied feature engineering in depth, covering the practical techniques most commonly applied in real-world projects including missing-value imputation strategies, categorical encoding choices, numeric feature scaling, the creation of derived features through arithmetic combinations, and binning of continuous variables into discrete intervals.
- Practised missing-value imputation using `SimpleImputer` from `sklearn.impute` with various strategies (mean, median, most-frequent, constant) and compared the impact of each strategy on downstream model performance, observing that the median strategy is often more robust than the mean when the data contains outliers.
- Studied advanced categorical encoding strategies beyond the basic one-hot and label encodings learned in the previous week, including target encoding and frequency encoding, and learned the practical scenarios in which each is more appropriate than one-hot encoding (particularly for high-cardinality categorical features).
- Worked with feature scaling in depth, comparing `StandardScaler` (zero mean, unit variance), `MinMaxScaler` (rescaling to a fixed range), and `RobustScaler` (using median and interquartile range instead of mean and standard deviation), and learned to choose between them based on the distribution shape and the presence of outliers.
- Studied k-fold cross-validation as a robust alternative to a single train-test split, using `cross_val_score` and `cross_validate` from `sklearn.model_selection`, and observed how cross-validation provides a much more reliable estimate of generalisation performance than any single split because the variance of the estimate is reduced through averaging across folds.
- Practised stratified k-fold cross-validation using `StratifiedKFold`, which preserves the class distribution in every fold and is essential for any classification problem with imbalanced classes.
- Studied hyperparameter tuning using `GridSearchCV`, which exhaustively evaluates every combination of hyperparameter values in a user-specified grid through cross-validation, and used it to tune the depth, leaf size, and feature count of a Random Forest on a public dataset.
- Compared `GridSearchCV` with `RandomizedSearchCV`, which samples hyperparameter combinations randomly from specified distributions rather than evaluating every combination exhaustively, and learned that randomised search typically achieves comparable results to grid search at a fraction of the computational cost when the hyperparameter space is large.
- Worked with Scikit-learn pipelines using `Pipeline` from `sklearn.pipeline` to chain together preprocessing steps (imputation, encoding, scaling) and a final estimator into a single object that exposes the standard fit-and-predict interface, which dramatically simplifies the prevention of data leakage during cross-validation and hyperparameter tuning.
- Studied the concept of data leakage through several worked examples, including the common pitfall of fitting a scaler on the full dataset before splitting (which leaks test statistics into the training process), and learned how the pipeline approach prevents this category of error by construction.
- Solved a small assignment that built an end-to-end Scikit-learn pipeline including imputation, scaling, one-hot encoding, and a Random Forest classifier, performed hyperparameter tuning through grid search with cross-validation, and reported the final cross-validated performance along with the selected hyperparameters.

---

## Technologies Used

- Scikit-learn — `SimpleImputer`, `StandardScaler`, `MinMaxScaler`, `RobustScaler`
- Scikit-learn — `cross_val_score`, `cross_validate`, `StratifiedKFold`
- Scikit-learn — `GridSearchCV`, `RandomizedSearchCV`
- Scikit-learn — `Pipeline`, `ColumnTransformer`
- Pandas and NumPy (data preparation)
- Matplotlib and Seaborn (cross-validation result visualization)
- Jupyter Notebook for interactive experimentation
- Visual Studio Code with the Jupyter extension
- pip and `requirements.txt`
- Git and GitHub

---

## Learnings

- Realised that feature engineering, despite receiving less attention than algorithm selection in introductory materials, is often the single most impactful determinant of model performance in real-world projects, because a well-engineered feature can improve any algorithm's performance more than swapping the algorithm itself.
- Understood the practical importance of cross-validation as a replacement for a single train-test split, because a single split can produce optimistic or pessimistic performance estimates purely by chance, while cross-validation averages across multiple splits and provides both a mean estimate and a measure of its variability.
- Picked up the value of stratified cross-validation for imbalanced classification problems, because random k-fold splitting can produce folds where the minority class is severely under-represented, which both degrades training and makes the evaluation unreliable.
- Learned that the choice between grid search and randomised search is a question of computational budget rather than methodology, because randomised search has been shown empirically to find competitive hyperparameter combinations with significantly less compute than exhaustive grid search.
- Got first-hand experience of how Scikit-learn pipelines transform what would otherwise be error-prone, manually-orchestrated preprocessing code into a single composable object, which is one of the most important productivity tools in the entire Scikit-learn ecosystem.
- Realised that data leakage is one of the most insidious sources of error in machine learning, because models trained with leaked information appear to perform exceptionally well during development but fail catastrophically in production when the leaked information is no longer available.
- Observed that combining pipelines with cross-validation and grid search produces a workflow where the entire preprocessing-plus-modelling-plus-tuning pipeline is treated as a single unit, which eliminates an entire class of bugs that arise when these steps are performed manually in sequence.
