# Week 20 — Remaining Dashboard Pages and ML Prediction Module

**Dates:** 19 May – 23 May 2026
**Location:** ThinkNext Technologies, Mohali
**Project:** ChampionsHub Analytics

---

## Tasks Done

- Continued the ChampionsHub Analytics project with the goal of completing the remaining six dashboard pages and the supplementary machine learning medal prediction module within the week, leaving the final week for polish, testing, and deployment.
- Built the Country-wise Analysis page, which allows the user to focus on a single selected country and view its complete Olympic history. The page accepts a country dropdown selection, displays metric cards for total medals, Olympic appearances, and average medals per Olympics, renders a line chart showing the medal timeline across all editions in which the country participated, produces a sport-versus-year heatmap highlighting the country's dominant sports, and lists the top athletes from the selected country in a bar chart and downloadable table.
- Built the Athlete-wise Analysis page, which focuses on the demographic and physical attributes of Olympic athletes. The page renders overlaid kernel density curves for athlete age across the Overall, Gold, Silver, and Bronze categories using Plotly Figure Factory, distribution curves for age by sport restricted to gold medalists, an interactive Plotly scatter plot of height versus weight coloured by medal and gender, and gender participation trend lines along with a pie chart for the most recent Olympic edition.
- Built the Country Comparison page, which allows two countries to be analysed side by side through a dual medal trend line chart, head-to-head metric cards comparing total medals, appearances, and averages, and sport-wise medal breakdown bar charts for both countries.
- Built the Athlete Search page, which supports multi-criteria search across the entire dataset through a text input for athlete name and dropdowns for country, sport, and medal type. The page returns a statistics table with athlete name, country, sport, gold count, active years, and a medal breakdown, along with a CSV download of the search results.
- Built the Regional Analysis page and the Sports Analytics page, which aggregate Olympic statistics by region and by sport respectively, providing the final two analytical perspectives required to complete the nine-page dashboard outlined in the project brief.
- Implemented custom CSS styling throughout the application by injecting raw CSS through `st.markdown` with the `unsafe_allow_html` parameter, applying gradient backgrounds to metric cards on the Overview page, themed colour schemes for charts, and a consistent typography hierarchy across all pages.
- Switched focus to the machine learning prediction module on the third day of the week, beginning with the implementation of `train.py` to train the Random Forest medal predictor on the cleaned Olympic dataset.
- Implemented the training pipeline in `train.py` covering feature selection (Sex, Age, Height, Weight, Year, Season, Sport), categorical encoding (Sex to binary, Season to integer, Sport to categorical codes), missing-value imputation (filling Age, Height, Weight with column means), feature scaling using `StandardScaler`, an 80/20 stratified train-test split on the medal class, model training using `RandomForestClassifier` with 100 estimators and balanced class weights, evaluation through a classification report on the held-out test set, and persistence of the trained model and the fitted scaler to disk using Joblib as `model.pkl` and `scaler.pkl`.
- Reviewed the classification report and observed the expected pattern of strong performance on the dominant ``No Medal'' class and weaker performance on the medalist classes due to the severe class imbalance, which validated the design choice to use balanced class weights and to communicate predictions through confidence scores rather than hard labels.
- Implemented the prediction interface in `show.py` as the supplementary dashboard page accessible from the sidebar, with a file uploader widget that accepts a CSV of athlete attributes, validation logic that confirms the presence of the required columns, application of the same encoding and scaling steps used during training, loading of the persisted model and scaler through Joblib, generation of predicted classes along with per-class probability scores, computation of confidence scores as the maximum probability across the four output classes, and a results table accompanied by a bar chart of prediction counts, a pie chart of medal distribution, a histogram of confidence scores, and attribute-wise box plots grouped by predicted medal.
- Tested the prediction module end to end by constructing a small CSV of fictitious athlete records and verifying that the predictions, the confidence scores, and the visualizations all rendered correctly without error.
- Committed the project at the end of each working day with descriptive commit messages, maintaining the day-by-day progress history that had proved useful during Week 19.

---

## Technologies Used

- Streamlit (six new dashboard pages, file uploader, custom CSS, sidebar navigation)
- Pandas (data manipulation, multi-criteria filtering, aggregation across all pages)
- NumPy (numerical operations supporting both analytics and machine learning)
- Plotly Express (interactive bar charts, line charts, pie charts, scatter plots across pages)
- Plotly Figure Factory (overlaid distribution curves on the Athlete-wise Analysis page)
- Seaborn and Matplotlib (heatmap visualization on the Country-wise Analysis page)
- Scikit-learn (`RandomForestClassifier`, `StandardScaler`, `train_test_split`, `classification_report`)
- Joblib (persistence of the trained model and fitted scaler)
- Visual Studio Code with Python extension
- Local Streamlit development server (`streamlit run`)
- Git and GitHub

---

## Learnings

- Realised that the consistent layout pattern established in Week 19 (filters at the top, metric cards, charts, tables with CSV downloads) accelerated the construction of the remaining six pages dramatically, because each new page reused the same skeleton with different helper function calls rather than requiring its own layout design from scratch.
- Understood the practical value of building the dashboard pages before the machine learning module, because completing the analytical pages first gave a clear understanding of the dataset structure and the patterns within it, which informed the feature selection for the predictive model.
- Picked up the importance of communicating model predictions through confidence scores rather than hard class labels, because in a domain with severe class imbalance like Olympic medal outcomes, hard labels obscure the model's true level of uncertainty about each prediction, while confidence scores let the user calibrate their interpretation accordingly.
- Learned that the design choice to use `class_weight='balanced'` in the Random Forest, despite producing worse overall accuracy than the default unbalanced setting, produced a more useful model in practice because it actually learned to distinguish between the medal classes rather than simply predicting ``No Medal'' for every input.
- Got first-hand experience of how the integration of the machine learning prediction module into the existing Streamlit application was significantly easier than expected, because the foundation phase Week 18 exercise that combined Streamlit with Scikit-learn had already worked out the relevant patterns.
- Realised that the file-upload-based prediction interface, while simple to implement, provided a much better user experience than the alternative of hard-coding athlete input forms with seven separate widgets, because users typically have data already in CSV form and want to process many records at once rather than entering them one by one.
- Observed that the project was on track for on-time completion at the end of Week 20, with all nine analytical pages and the supplementary prediction module functional, leaving the final week available for polish, testing, deployment, and the project report that would accompany the deliverable.
