# Week 9 — Plotly Express: Interactive Visualizations for the Web

**Dates:** 3 March – 7 March 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Continued the data visualization portion of the training curriculum with Plotly Express, the high-level interface to the Plotly graphing library that produces fully interactive, browser-rendered charts directly from Pandas DataFrames.
- Studied the rationale behind learning a third visualization library after Matplotlib and Seaborn by comparing static and interactive output, observing how Plotly charts support zoom, pan, hover tooltips, legend toggling, and dynamic resizing directly in the browser without any additional code.
- Installed Plotly inside the existing virtual environment using `pip install plotly` and verified the installation by importing `plotly.express` as the conventional alias `px` in a Jupyter notebook.
- Studied the Plotly Express API design, which favours a single function call per chart type with consistent parameter naming across all functions, in contrast to Matplotlib's procedural style and Seaborn's mixed conventions.
- Practised the standard interactive chart types including line charts (`px.line`), bar charts (`px.bar`), pie charts (`px.pie`), scatter plots (`px.scatter`), histograms (`px.histogram`), and box plots (`px.box`), and observed how each function consumes a Pandas DataFrame along with named column arguments for the axes and grouping.
- Worked with the `color`, `size`, `symbol`, `hover_data`, and `hover_name` parameters that automatically produce multi-group visualizations with rich on-hover information, replacing what would otherwise require manual loop construction and tooltip handling in Matplotlib.
- Studied the `facet_row` and `facet_col` parameters that produce small-multiple visualizations with one panel per category, comparable to Seaborn's FacetGrid but with full interactivity preserved in every panel.
- Practised customising Plotly charts using the `update_layout` and `update_traces` methods on the returned Figure object, which allow titles, axis labels, legend positions, and colour palettes to be overridden after the initial chart is constructed.
- Explored interactive scatter plots with continuous and discrete colour mappings, and observed how Plotly automatically generates appropriate colour bars and legends based on the data type of the column passed to the `color` parameter.
- Worked with Plotly Figure Factory (`plotly.figure_factory`) for specialised chart types such as overlaid distribution curves (`create_distplot`), which are not directly available in Plotly Express but are essential for certain analytical patterns.
- Studied the relationship between Plotly Express (the high-level interface) and Plotly Graph Objects (the lower-level interface), and observed how Express functions ultimately return Graph Objects that can be further customised when fine-grained control is needed.
- Solved a small assignment that loaded a real CSV dataset, performed Pandas aggregation, and produced a multi-chart Plotly Express dashboard with interactive line, bar, and scatter visualizations all rendered in a single Jupyter notebook.

---

## Technologies Used

- Plotly Express
- Plotly Figure Factory (for distribution plots)
- Plotly Graph Objects (introduced briefly for customisation)
- Pandas (Plotly Express operates on DataFrames)
- Jupyter Notebook for interactive experimentation
- Visual Studio Code with the Jupyter extension
- pip and `requirements.txt`
- Git and GitHub

---

## Learnings

- Realised that interactivity is not merely a cosmetic feature but a fundamentally different way of exploring data, because the ability to zoom into a specific region, hover for exact values, and toggle legend entries reveals information that static charts simply cannot convey.
- Understood the practical advantage of Plotly Express's consistent API design, because once a few function calls are understood, almost every other chart type can be produced by pattern recognition rather than by looking up the documentation each time.
- Picked up the value of the automatic colour and size legends that Plotly Express generates from named DataFrame columns, because manually managing legends across multi-group plots is one of the most tedious aspects of low-level plotting libraries.
- Learned that facet plots produced by Plotly Express preserve full interactivity in every panel, which makes them significantly more useful for exploration than equivalent static facet plots produced by Seaborn.
- Got first-hand experience of how the `update_layout` and `update_traces` methods provide an escape hatch from the conciseness of the Express API when more control is needed, allowing a single workflow to start simple and become as detailed as required.
- Realised that the choice between Matplotlib, Seaborn, and Plotly is not about which library is best in absolute terms but about which is most appropriate for the audience: Matplotlib and Seaborn for static publication-quality output, Plotly for interactive web-delivered analytics.
- Observed that Plotly charts integrate naturally with web frameworks such as Streamlit and Dash, which positions Plotly as the obvious choice for building data dashboards that will be consumed in a browser rather than printed in a report.
