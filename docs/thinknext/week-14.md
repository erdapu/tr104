# Week 14 — Streamlit Advanced: Multi-Page Apps, Caching, and Custom Styling

**Dates:** 7 April – 11 April 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Continued the Streamlit portion of the curriculum with the advanced topics necessary for building production-quality dashboards, namely multi-page application architecture, performance optimisation through caching, session state management, custom visual styling, and deployment preparation.
- Studied the two approaches to multi-page Streamlit applications: the older sidebar-radio-based router where a single script handles all pages through conditional branching, and the newer file-based `pages/` directory convention where each page is a separate Python file automatically discovered by Streamlit.
- Practised the sidebar-radio routing pattern by building a small three-page application with shared filter state in the sidebar and three distinct analytical views in the main panel, observing how this pattern is particularly suitable when pages share significant filter state.
- Studied the file-based routing convention by reorganising the same three-page application into a top-level `app.py` plus a `pages/` directory, and observed how this pattern is preferable when each page is largely independent and benefits from its own URL.
- Worked with Streamlit's caching decorators in depth, including `@st.cache_data` for caching dataset loads and computational results, and `@st.cache_resource` for caching expensive-to-create objects such as machine learning models and database connections.
- Practised the use of `@st.cache_data` on the CSV loading function from a small project, and measured the dramatic difference in page-load time between the cached and uncached versions, confirming that caching is the single most impactful performance optimisation in any non-trivial Streamlit application.
- Studied Streamlit's session state mechanism (`st.session_state`), which allows arbitrary Python objects to persist across script re-runs within a single user session, and used it to build a small example with a counter button and a persistent shopping list.
- Worked with form-based input grouping using `st.form` and `st.form_submit_button`, which defer widget value reading until the user explicitly submits the form, replacing the default behaviour of re-running the script on every widget interaction.
- Studied custom visual styling by injecting raw CSS through `st.markdown` with the `unsafe_allow_html` parameter, and used this technique to apply gradient backgrounds to metric cards, customise font families, and override the default Streamlit colour scheme.
- Explored the Streamlit configuration system using the `.streamlit/config.toml` file, which allows the default theme (primary colour, background colour, text colour, font family) to be customised at the application level without injecting CSS into every page.
- Studied deployment preparation by creating a `requirements.txt` file capturing all dependencies, a `Procfile` for Heroku-style platforms, and a `setup.sh` shell script that configures the Streamlit server port and headless mode required for cloud hosting.
- Deployed a sample application to Streamlit Community Cloud as a deployment practice exercise, configuring the GitHub integration so that every commit to the main branch automatically triggered a redeployment of the live application.
- Solved a small assignment that converted the IPL EDA mini-project from Week 12 into a multi-page Streamlit dashboard with cached data loading, sidebar filters, custom CSS-styled metric cards, and a deployed live URL.

---

## Technologies Used

- Streamlit (multi-page routing, caching, session state, forms, custom CSS)
- Pandas (data loading and aggregation with cached loaders)
- Plotly Express (interactive charts within Streamlit)
- Visual Studio Code with Python extension
- pip and `requirements.txt`
- `Procfile` and `setup.sh` for cloud deployment configuration
- Streamlit Community Cloud (deployment platform)
- Git and GitHub

---

## Learnings

- Realised that the caching decorators are not a marginal performance optimisation but the single most impactful technique for making any non-trivial Streamlit application usable, because without caching, every widget interaction triggers a full re-execution of expensive operations like CSV loading or model inference.
- Understood the practical distinction between `@st.cache_data` and `@st.cache_resource`, because using the wrong decorator either fails to share resources properly (causing memory bloat) or fails to invalidate stale data (causing incorrect results), both of which are subtle failure modes.
- Picked up the importance of session state as the only mechanism for preserving values across script re-runs within a user session, because Streamlit's default reactive model destroys all in-script variables on every re-execution, which would otherwise make stateful interactions impossible.
- Learned that the file-based `pages/` routing convention is significantly cleaner than the sidebar-radio pattern for applications where each page is largely self-contained, because each page becomes its own importable Python file with its own URL and its own scope.
- Got first-hand experience of how custom CSS injection through `st.markdown` with `unsafe_allow_html` provides an escape hatch from Streamlit's default appearance, which is essential for any application that needs to look distinctively branded rather than generic.
- Realised that the cycle of writing the code locally, committing to GitHub, and watching Streamlit Cloud automatically redeploy the application is one of the smoothest end-to-end deployment workflows available in any modern web framework, particularly because it does not require any container or server configuration knowledge.
- Observed that converting an existing Jupyter notebook (such as the IPL EDA project) into a Streamlit application reinforces all of the foundation phase skills simultaneously, because the conversion requires data loading, cleaning, aggregation, visualization, and UI design to come together in one cohesive product.
