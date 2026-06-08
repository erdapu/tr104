# Week 13 — Streamlit Basics: Widgets and Layouts

**Dates:** 31 March – 4 April 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Began the interactive web application portion of the training curriculum with Streamlit, the open-source Python framework that allows complete data applications to be built in pure Python without requiring any knowledge of HTML, CSS, or JavaScript.
- Studied the rationale behind Streamlit by comparing the effort required to build a simple interactive dashboard in three different ways: a Flask web application with custom HTML templates, a Jupyter notebook with widget-based interactivity, and a Streamlit application, observing that Streamlit produces an equivalent result with significantly less code and a far cleaner programming model than either alternative.
- Installed Streamlit inside the existing virtual environment using `pip install streamlit` and verified the installation by running the bundled `streamlit hello` demo, which automatically opened a browser tab displaying a multi-page example application.
- Studied the Streamlit reactive execution model, where the entire script is re-run from top to bottom on every widget interaction, and learned the practical implications of this model for state management, performance, and the structure of typical Streamlit applications.
- Practised the basic text and display commands including `st.title`, `st.header`, `st.subheader`, `st.text`, `st.markdown`, `st.write`, and `st.code`, and observed how `st.write` accepts almost any Python object including DataFrames, charts, and dictionaries, automatically choosing an appropriate rendering for each type.
- Worked with the standard input widgets including text inputs (`st.text_input`, `st.text_area`), numeric inputs (`st.number_input`, `st.slider`), selection widgets (`st.selectbox`, `st.multiselect`, `st.radio`, `st.checkbox`), date and time pickers (`st.date_input`, `st.time_input`), and file uploaders (`st.file_uploader`).
- Studied the display widgets including metric cards (`st.metric`), data tables (`st.dataframe`, `st.table`), JSON display (`st.json`), and progress indicators (`st.progress`, `st.spinner`), and learned how each is appropriate for different categories of output.
- Practised the integration of charts from the visualization libraries learned earlier, using `st.pyplot` for Matplotlib and Seaborn figures, `st.plotly_chart` for Plotly figures, and the built-in `st.line_chart`, `st.bar_chart`, and `st.area_chart` for quick Pandas-based visualizations.
- Studied layout primitives including columns (`st.columns`), expanders (`st.expander`), tabs (`st.tabs`), and containers (`st.container`), and built several small layouts that combine widgets and charts in multi-column dashboards.
- Worked with the persistent sidebar through `st.sidebar`, which provides a left-hand panel that remains visible across all pages of an application, ideal for navigation menus and global filter controls.
- Solved a small assignment that loaded a CSV dataset, added sidebar filters for category and date range, and displayed a metric card, a filtered data table, and a Plotly bar chart side by side in a two-column layout.

---

## Technologies Used

- Streamlit
- Pandas (data loading and aggregation feeding into the dashboard)
- Matplotlib, Seaborn, and Plotly Express (visualization integrated into Streamlit)
- Visual Studio Code with Python extension
- pip and `requirements.txt`
- Local Streamlit development server (`streamlit run`)
- Git and GitHub

---

## Learnings

- Realised that Streamlit's value comes not from any single feature but from the fact that an entire data application can be written as a top-to-bottom Python script, which removes the entire conceptual burden of separating frontend and backend code that traditional web frameworks impose.
- Understood the practical implications of the reactive re-run model, because every widget interaction re-executes the script from the top, which means expensive operations like loading large datasets must be cached or they will be repeated unnecessarily on every interaction.
- Picked up the value of `st.write` as an exceptionally versatile display function, because passing almost any Python object to it produces a sensible rendering, which dramatically reduces the friction of putting analytical results into the user interface.
- Learned that the layout primitives such as columns and tabs are surprisingly expressive despite their simple API, because complex multi-panel dashboards can be constructed by nesting them rather than by writing custom HTML.
- Got first-hand experience of how the persistent sidebar pattern, which is built into Streamlit at the framework level, encourages a consistent user interface design where navigation and global filters always appear in a predictable location.
- Realised that the workflow of editing a Python file in VS Code and watching the Streamlit application auto-reload in the browser is one of the most pleasant developer experiences available in any web framework, because the cycle between code change and visible result is essentially instantaneous.
- Observed that Streamlit's reactive model, while convenient for small applications, requires careful thought about caching and session state for any application beyond a handful of pages, which sets up the topics for the next week.
