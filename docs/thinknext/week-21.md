# Week 21 — Polish, Testing, Deployment, and Training Wrap-up

**Dates:** 26 May – 29 May 2026
**Location:** ThinkNext Technologies, Mohali
**Project:** ChampionsHub Analytics

---

## Tasks Done

- Entered the final week of the five-month industrial training programme with the goal of completing the polish and testing of the ChampionsHub Analytics application, deploying it to Streamlit Community Cloud, finalising the project report, and completing the personal exit formalities at ThinkNext Technologies within the available four working days.
- Spent the first day on full end-to-end testing of the application, walking through every one of the nine analytical dashboard pages with a comprehensive set of filter combinations to confirm that every chart, metric card, and CSV download functioned correctly, and that no page produced unexpected errors or empty visualizations under any reasonable input.
- Identified and fixed several small issues surfaced during testing, including a NaN-related rendering failure in one of the pie charts that occurred for filter combinations with missing medal data, an inconsistent date format on the CSV export of the Athlete Search page, and a colour palette mismatch on the Country Comparison page where the two countries were assigned non-distinguishable shades of the same colour.
- Performed validation testing by cross-checking the medal tallies for several well-known cases (such as the United States all-time medal totals, India's hockey gold count, and Michael Phelps's individual medal record) against publicly available Olympic records from the International Olympic Committee website and Wikipedia, confirming that the platform's aggregations matched the official numbers in every case.
- Conducted edge case testing focused on unusual filter combinations including filter selections that return zero matching records, filter selections that return only a single record (such as countries that appeared in only one Olympic edition), and CSV uploads to the prediction module with missing columns or non-CSV file types, confirming that the application handled each gracefully with informative error messages rather than crashing.
- Performed performance measurements on a standard development machine to confirm that the initial page load completed within 4 to 6 seconds, that filter changes produced visualization updates within 1 second on most pages and within 2 seconds on the heatmap-heavy pages, that machine learning predictions on a 100-record CSV upload returned within 2 seconds including visualization rendering, and that the application operated within approximately 300 to 400 MB of memory during typical use.
- Polished the visual appearance of the application by adjusting the gradient styling on the metric cards, refining the colour palette across all charts for visual consistency, standardising chart titles and axis labels across pages, and adding small explanatory tooltips next to filter widgets to help first-time users understand each control.
- Created the deployment configuration files including the final `requirements.txt` capturing all dependencies, a `Procfile` declaring the command to start the Streamlit application on Heroku-style platforms, and a `setup.sh` shell script configuring the Streamlit server port and headless mode required for cloud hosting.
- Spent the second day on deployment to Streamlit Community Cloud by connecting the project's GitHub repository to a new Streamlit Cloud application, configuring the entry point as `app.py`, and waiting for the platform to install the dependencies and launch the application, which became publicly accessible at a permanent Streamlit Cloud URL within a few minutes.
- Performed a smoke test on the deployed application by walking through the same set of filter combinations on the public URL that had been tested locally the previous day, confirming that the production behaviour matched the local development environment in every respect including the rendering of custom CSS, the loading of the persisted machine learning model, and the functioning of the CSV download and upload features.
- Spent the third day on the project report, drafting the introduction, problem formulation, proposed system, requirement specification, system design, implementation details, testing techniques, results, and conclusion sections, accompanied by screenshots of each major dashboard page that had been captured during the testing exercise on the first day of the week.
- Reviewed the draft report with the training mentor, incorporated feedback that primarily concerned tightening the language in the system design chapter, adding a feasibility study section before the requirement specification, and including an explicit limitations subsection in the conclusion that acknowledged the constraints of the predictive model and the dataset.
- Spent the final day on the personal exit formalities at ThinkNext Technologies, including the return of the workstation, the collection of the training completion certificate, the closing conversation with the training mentor, and an informal farewell with the rest of the training batch that had spent the past five months together.
- Reflected on the entire five-month training programme as a single coherent learning experience that progressed naturally from Python fundamentals through to a deployed machine learning-powered data analytics application, and committed the final version of the ChampionsHub Analytics codebase to GitHub with a tagged release marking the formal end of the project.

---

## Technologies Used

- Streamlit (production deployment, custom CSS polish, performance optimisation)
- Pandas, NumPy, Plotly, Seaborn, Matplotlib, Scikit-learn, Joblib (entire project stack carried forward)
- `Procfile`, `setup.sh`, `requirements.txt` (deployment configuration)
- Streamlit Community Cloud (production hosting platform)
- Git and GitHub (final commit and tagged release)
- Visual Studio Code with Python extension (final code review and polish)
- LaTeX (project report drafting with screenshots and tables)

---

## Learnings

- Realised that the final week of a project is best treated as a separate phase of work focused on polish, validation, and deployment rather than on new feature development, because the value of a smooth deployment and a complete report often exceeds the value of one more analytical page that might have been added under time pressure.
- Understood the practical importance of cross-checking analytical outputs against an independent authoritative source during validation testing, because the platform's medal tallies could only be trusted by external users if they matched the official Olympic records in every well-known case.
- Picked up the value of a systematic edge case testing pass at the end of a project, because unusual filter combinations and malformed inputs are exactly the kinds of conditions that real users will eventually trigger, and catching the resulting failures during the controlled testing phase is dramatically easier than catching them after deployment.
- Learned that deployment to Streamlit Community Cloud was significantly easier than expected, because the combination of a `requirements.txt`, a GitHub repository, and the Streamlit Cloud GitHub integration produced a working public URL within minutes without requiring any container or server configuration knowledge.
- Got first-hand experience of how writing a structured project report at the end of an engineering project consolidates the learning significantly, because the act of explaining the design choices, the implementation details, and the testing methodology in writing forces a depth of understanding that simply building the project does not by itself produce.
- Realised that the training programme had been deliberately structured so that the final project demanded the integration of skills from every previous phase, because the data preprocessing relied on Pandas, the dashboard pages relied on Streamlit and the visualization libraries, the prediction module relied on Scikit-learn and Joblib, and the project report relied on the structured thinking that had been practised throughout the curriculum.
- Reflected at the end of the training that the cumulative effect of five months of structured progression from Python basics through to a deployed analytics application produced a level of practical capability that no single course on any one of these topics could have produced in isolation, validating the time investment in the foundational weeks even when the connection to the final project was not immediately visible.
