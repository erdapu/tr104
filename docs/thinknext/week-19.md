# Week 19 — ChampionsHub Project Kick-off and First Dashboard Pages

**Dates:** 12 May – 16 May 2026
**Location:** ThinkNext Technologies, Mohali
**Project:** ChampionsHub Analytics

---

## Tasks Done

- Began the project phase of the training with the ChampionsHub Analytics project, applying the entire foundation phase skill set to build a complete, deployable Streamlit-based Olympic data analytics platform within the three-week project timeline.
- Started the week with a detailed planning session that translated the project brief received at the end of the previous week into a concrete week-by-week breakdown: Week 19 would deliver the data preprocessing pipeline, the helper function library, and the first three dashboard pages; Week 20 would complete the remaining dashboard pages and the machine learning prediction module; and Week 21 would focus on polish, testing, and production deployment.
- Set up the project directory structure with separate Python files for the preprocessing pipeline (`preprocessor.py`), the reusable analytical helper functions (`helper.py`), the main Streamlit application (`app.py`), and the machine learning training and prediction scripts (`train.py` and `show.py`).
- Created a fresh Python virtual environment for the project and installed the required dependencies (Streamlit, Pandas, NumPy, Plotly, Seaborn, Matplotlib, Scikit-learn, and Joblib), committing the resulting `requirements.txt` to the project repository at the very start.
- Implemented the data preprocessing pipeline in `preprocessor.py` as a single function that loads the raw `athlete_events.csv` and `noc_regions.csv` files, filters the athlete events DataFrame to retain only Summer Olympics records, merges with the NOC regions DataFrame using a left join on the NOC code, removes duplicate rows, fills missing values in the Medal column with the placeholder ``No Medal'', and one-hot encodes the Medal column into three binary columns (Gold, Silver, Bronze).
- Validated the preprocessing output by inspecting the cleaned DataFrame in Jupyter, confirming that the row count dropped from approximately 271,000 to approximately 230,000 after Summer filtering, that the region column was correctly populated for the vast majority of records, and that the three new medal columns summed correctly to the total medal count per record.
- Implemented the reusable helper function library in `helper.py`, including functions for medal tally aggregation by country and year, country and year list generation for dropdown widgets, year-wise trend computation for line charts, sport-versus-year heatmap pivot construction, and athlete ranking by total medals.
- Tested each helper function independently in Jupyter against the cleaned DataFrame, comparing the outputs to manually computed expected values for several known cases (such as the all-time medal totals of the United States and the United Kingdom) to confirm correctness before integration into the dashboard.
- Built the first three dashboard pages of the application in `app.py`, namely the App Overview page (welcome banner with gradient styling, six aggregate metric cards, quick statistics summary), the Medal Tally page (year and country dropdown filters, metric cards for Gold/Silver/Bronze/total counts, bar chart of leading countries, pie chart of medal type distribution, tabular medal tally with CSV download), and the Overall Analysis page (six aggregate metric cards, three line charts for nations/events/athletes over time, Seaborn heatmap of sport activity across all years, table of top 15 athletes).
- Implemented the sidebar navigation using a radio-button widget that switches between the available pages, with each page rendered as a separate top-level branch in the main script body, following the page routing pattern practised in Week 14.
- Tested the three implemented pages end to end in the browser by running `streamlit run app.py` and exercising every filter combination and CSV download button, fixing several minor bugs related to NaN handling in pie charts and edge cases for filter combinations that returned empty result sets.
- Committed the project at the end of each working day with descriptive commit messages, ensuring a clear history of which functionality was added on which day in case any change needed to be reverted later in the week.

---

## Technologies Used

- Streamlit (multi-page application with sidebar navigation and dashboard rendering)
- Pandas (data preprocessing, aggregation, pivot tables)
- NumPy (numerical operations supporting preprocessing)
- Plotly Express (interactive bar charts and pie charts)
- Seaborn and Matplotlib (heatmap visualization on the Overall Analysis page)
- Jupyter Notebook (validation of preprocessing output and helper functions)
- Visual Studio Code with Python extension
- pip and `requirements.txt` (dependency management)
- Local Streamlit development server (`streamlit run`)
- Git and GitHub (project repository)

---

## Learnings

- Realised that the discipline of building the preprocessing pipeline and the helper function library before any dashboard page produced a significant productivity advantage later in the week, because every dashboard page could be built by composing existing helper functions rather than by writing new aggregation logic each time.
- Understood the practical value of validating each helper function in Jupyter against a known expected value before integrating it into the dashboard, because catching an aggregation bug in an isolated Jupyter cell is dramatically easier than catching the same bug after it has propagated into a rendered chart inside a Streamlit page.
- Picked up the importance of caching the cleaned DataFrame using Streamlit's `@st.cache_data` decorator, because without caching, every widget interaction on every dashboard page would trigger the entire preprocessing pipeline to run again, which would make the application unusably slow on the cleaned dataset of approximately 230,000 records.
- Learned that the choice to one-hot encode the Medal column at the preprocessing stage rather than at the aggregation stage paid off many times over, because every subsequent aggregation by medal type could be expressed as a simple column sum rather than a more complex conditional aggregation.
- Got first-hand experience of how the foundation phase skills came together naturally in the project, because the same Pandas, Plotly, Seaborn, and Streamlit patterns that had been practised in isolation during earlier weeks combined cleanly into the dashboard pages without requiring any new conceptual learning.
- Realised that the consistent layout pattern of filter widgets at the top, followed by metric cards, followed by charts, followed by tables with CSV downloads, was easy to replicate across the three pages built this week and would serve as a reusable template for the remaining pages in Week 20.
- Observed that committing the project at the end of each working day with descriptive commit messages was particularly valuable during a fast-paced project week, because it produced a precise day-by-day history of progress that would be useful both for debugging and for the eventual project report.
