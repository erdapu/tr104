# Week 16 — Decision Trees, Ensembles, and the Random Forest

**Dates:** 21 April – 25 April 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Continued the machine learning portion of the training curriculum with a focused deep dive into tree-based methods, beginning with single decision trees and progressing through ensemble methods culminating in the Random Forest algorithm that would later power the medal prediction module of the ChampionsHub Analytics project.
- Studied the decision tree algorithm in depth, including the intuition behind recursive partitioning of the feature space, the role of impurity measures (Gini impurity and entropy) in selecting the best split at each node, and the meaning of the depth, leaf, and root concepts in tree terminology.
- Practised fitting decision trees using `DecisionTreeClassifier` from `sklearn.tree` on the Iris dataset and several other classification datasets, varying the `max_depth`, `min_samples_split`, and `min_samples_leaf` hyperparameters to observe their effect on model complexity and test accuracy.
- Visualised trained decision trees using `sklearn.tree.plot_tree` and the alternative `export_graphviz` function followed by Graphviz rendering, and observed how interpretable a small decision tree is compared to other classification algorithms because every prediction can be traced through a clear sequence of feature comparisons.
- Studied the phenomenon of overfitting in decision trees, where a deeply grown tree achieves perfect training accuracy by memorising the training data while performing poorly on the test data, and learned to recognise overfitting through the gap between training and test scores.
- Practised pruning techniques to combat overfitting, including pre-pruning through `max_depth` and `min_samples_leaf` constraints, and post-pruning through the `ccp_alpha` cost-complexity pruning parameter that uses cross-validation to select the optimal tree size.
- Studied the rationale for ensemble methods through the conceptual argument that aggregating predictions from many weak learners produces a stronger learner than any individual member, formalised through the concepts of variance reduction (bagging) and bias reduction (boosting).
- Worked with the Random Forest algorithm in detail using `RandomForestClassifier` from `sklearn.ensemble`, studying how it combines bootstrap aggregation of training samples with random feature subset selection at each split to produce a diverse ensemble of decorrelated decision trees.
- Practised tuning the most important Random Forest hyperparameters including `n_estimators` (the number of trees), `max_depth` (the maximum depth of each tree), `max_features` (the size of the random feature subset at each split), and `class_weight` (the per-class weight used to compensate for class imbalance).
- Explored the feature importance scores produced by trained Random Forest models through the `feature_importances_` attribute, and learned how to interpret them as a quick proxy for which features the model considers most useful for prediction.
- Studied the practical importance of the `class_weight='balanced'` setting whenever the training data has imbalanced classes, because this setting automatically adjusts the loss function to compensate for the under-representation of minority classes without requiring manual oversampling or undersampling.
- Compared the performance of single Decision Trees, Random Forests, and the Gradient Boosting Classifier on the same dataset, observing the typical pattern where the ensemble methods outperform the single tree by a significant margin at the cost of slightly longer training time and reduced interpretability.
- Solved a small assignment that loaded a public CSV classification dataset, performed the train-test split with stratified sampling, fitted a Random Forest with reasonable hyperparameters, evaluated it through a classification report and feature importance ranking, and produced a short written analysis of the results.

---

## Technologies Used

- Scikit-learn — `DecisionTreeClassifier`, `RandomForestClassifier`, `GradientBoostingClassifier`
- Scikit-learn — `plot_tree`, `export_graphviz`
- Scikit-learn — `train_test_split`, `classification_report`, `confusion_matrix`
- Graphviz (rendering of exported decision tree diagrams)
- Pandas and NumPy (data preparation and numerical operations)
- Matplotlib and Seaborn (feature importance plots and confusion matrix heatmaps)
- Jupyter Notebook for interactive experimentation
- Visual Studio Code with the Jupyter extension
- pip and `requirements.txt`
- Git and GitHub

---

## Learnings

- Realised that a single decision tree is one of the most interpretable machine learning models available, because every prediction can be traced through a clear sequence of feature comparisons that a non-technical user can follow, but that this interpretability comes at the cost of brittle performance on unseen data due to the algorithm's tendency to overfit.
- Understood the practical motivation for ensemble methods, because the gap between a single decision tree and a Random Forest on the same dataset is often dramatic enough that the additional training cost is more than justified by the resulting accuracy improvement.
- Picked up the value of the Random Forest's combination of bootstrap aggregation and random feature selection, because the two techniques together produce ensembles whose individual members are decorrelated enough that aggregating their predictions actually reduces variance, which would not happen with identical trees fitted to identical data.
- Learned that the `class_weight='balanced'` setting is one of the most practically important Random Forest options for real-world datasets, because almost every interesting classification problem has some degree of class imbalance, and ignoring it produces models that achieve high accuracy by simply predicting the majority class.
- Got first-hand experience of how the feature importance scores produced by a Random Forest provide a quick and useful sanity check on whether the model is learning patterns that align with domain intuition, because features that the analyst expects to be predictive should typically appear near the top of the importance ranking.
- Realised that the choice of hyperparameters for a Random Forest has surprisingly subtle effects, because increasing `n_estimators` indefinitely produces diminishing returns while decreasing `max_features` increases tree diversity but reduces individual tree quality, requiring empirical tuning rather than universal defaults.
- Observed that the Random Forest's reputation as a robust, low-tuning, high-baseline algorithm is well-deserved, because its default hyperparameters typically produce competitive results on the first attempt, which makes it an excellent baseline against which more specialised algorithms can be compared.
