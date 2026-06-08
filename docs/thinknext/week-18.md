# Week 18 — Model Persistence, End-to-End Workflow, and Foundation Phase Wrap-up

**Dates:** 5 May – 9 May 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Entered the final week of the foundation phase of the training programme with the goal of consolidating the machine learning skills into a deployable end-to-end workflow, learning model persistence for production use, and preparing for the three-week ChampionsHub Analytics project that would begin the following week.
- Studied model persistence in depth, comparing the standard `pickle` module from the Python standard library against `joblib` from the Scikit-learn ecosystem, and learned that `joblib` is preferred for machine learning artifacts because it is significantly more efficient at serialising the large NumPy arrays that form the bulk of trained model state.
- Practised saving trained models and fitted preprocessors to disk using `joblib.dump` with various compression settings, and loading them back into memory using `joblib.load` in a separate Python session, confirming that the loaded model produces identical predictions to the original.
- Studied the practical importance of persisting the entire preprocessing pipeline alongside the model rather than just the model itself, because production prediction requires every input to go through exactly the same encoding, imputation, and scaling steps that the training data went through.
- Built a complete end-to-end machine learning workflow on a public dataset that included data loading, exploratory analysis, feature engineering, train-test splitting, pipeline construction with preprocessing and a Random Forest classifier, cross-validated hyperparameter tuning, final model training on the full training set, evaluation on the held-out test set, and persistence of the trained pipeline to disk.
- Wrote a separate Python script that loaded the persisted pipeline and produced predictions on a small batch of new records, simulating the production prediction workflow that would later be implemented in the ChampionsHub Analytics medal prediction module.
- Studied the broader topic of putting machine learning models into production, including the conceptual distinction between batch prediction (processing many records at once on a schedule) and online prediction (responding to one record at a time in real time), and learned which deployment pattern is appropriate for which kind of application.
- Practised the integration of a persisted machine learning model into a Streamlit application by combining the Scikit-learn skills from the past three weeks with the Streamlit skills from Week 13 and Week 14, building a small prediction dashboard that accepted user input through widgets and returned model predictions in real time.
- Reviewed the entire foundation phase syllabus with the training mentor and the rest of the batch, walking through the skills acquired over the past eighteen weeks and identifying which of them would be most directly applicable to the upcoming ChampionsHub Analytics project.
- Received the project brief for ChampionsHub Analytics on the last day of the week, including the choice of dataset (the public Kaggle Olympic Games dataset spanning 1896 to 2024), the required platform (a Streamlit dashboard with multiple analytical pages), the supplementary feature (a machine-learning-based medal prediction module), and the expected timeline (three weeks).
- Spent the last day on initial project planning, including downloading the dataset, performing a quick structural inspection in Jupyter to confirm the dataset characteristics, sketching the high-level module breakdown for the dashboard, and creating a fresh Git repository on GitHub to host the project source code.
- Reflected on the foundation phase as a complete unit, recognising that each week's content had built directly on the previous week and that the cumulative effect was a coherent skill set rather than a collection of unrelated topics.

---

## Technologies Used

- Joblib (model and pipeline persistence)
- Scikit-learn (end-to-end ML workflow, pipelines, Random Forest, cross-validation, grid search)
- Streamlit (integration of a persisted model into a small prediction dashboard)
- Pandas and NumPy (data preparation)
- Matplotlib, Seaborn, and Plotly Express (visualization across the end-to-end workflow)
- Jupyter Notebook for end-to-end project structuring
- Visual Studio Code with the Jupyter extension
- pip and `requirements.txt`
- Git and GitHub (new repository for the ChampionsHub Analytics project)

---

## Learnings

- Realised that model persistence is one of the most practically important topics in the entire machine learning curriculum, because a model that cannot be saved and loaded reliably cannot be used in any production context, regardless of how good its predictions are.
- Understood the practical importance of persisting the entire preprocessing pipeline alongside the model, because failing to do so leads to subtle bugs in production where input features are encoded or scaled differently from how the model expects, producing predictions that look reasonable but are actually nonsensical.
- Picked up the conceptual distinction between batch and online prediction, because the choice between the two has significant implications for application architecture, deployment infrastructure, and the latency budget within which predictions must be produced.
- Learned that the integration of a Scikit-learn model into a Streamlit application is remarkably straightforward when both components are well understood, because Streamlit's reactive model and Scikit-learn's fit-predict pattern combine naturally without requiring any glue framework.
- Got first-hand experience of how reviewing an entire training phase at its conclusion produces a depth of understanding that is qualitatively different from learning each week in isolation, because the review forces the relationships between topics to be made explicit.
- Realised that the foundation phase had been deliberately designed as a build-up toward the ChampionsHub Analytics project, with each week introducing exactly the skills needed to handle the corresponding aspect of the project (Pandas for data preprocessing, visualization libraries for the dashboard pages, Streamlit for the web interface, and Scikit-learn for the prediction module).
- Observed that the transition from the structured foundation phase to the open-ended project phase requires a noticeable mental shift, because the project demands the application of skills to a self-defined problem rather than the practising of techniques on mentor-provided exercises, which is precisely the kind of work that real-world data analytics consists of.
