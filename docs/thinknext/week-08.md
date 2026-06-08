# Week 8 — Seaborn: Statistical Plots, Heatmaps, and Distributions

**Dates:** 24 February – 28 February 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Continued the data visualization portion of the training curriculum with Seaborn, a statistical visualization library built on top of Matplotlib that provides higher-level abstractions for common analytical chart types.
- Studied the rationale behind Seaborn by comparing equivalent plots produced with raw Matplotlib and with Seaborn, observing how Seaborn produces visually polished output with sensible defaults and significantly less code, particularly for statistical chart types such as box plots, violin plots, and heatmaps.
- Installed Seaborn inside the existing virtual environment using `pip install seaborn` and verified the installation by importing it as the conventional alias `sns` in a Jupyter notebook.
- Practised the fundamental Seaborn pattern of operating directly on Pandas DataFrames using the `data`, `x`, `y`, and `hue` parameters, observing how Seaborn's tidy-data convention dramatically simplifies the construction of grouped and faceted visualizations.
- Worked through the standard distribution plots including histograms (`sns.histplot`), kernel density estimates (`sns.kdeplot`), empirical cumulative distribution function plots (`sns.ecdfplot`), and rug plots (`sns.rugplot`), and learned when each is appropriate for understanding the shape of a single variable.
- Practised categorical plots including box plots (`sns.boxplot`), violin plots (`sns.violinplot`), strip plots (`sns.stripplot`), and swarm plots (`sns.swarmplot`), and learned how each conveys different aspects of the distribution of a numeric variable across categorical groups.
- Studied relational plots including scatter plots (`sns.scatterplot`) and line plots (`sns.lineplot`), and observed how the addition of a `hue` parameter automatically produces colour-coded multi-group visualizations that would require manual loop construction in raw Matplotlib.
- Worked extensively with heatmaps using `sns.heatmap`, including parameters for colour map selection (`cmap`), annotation of cell values (`annot`, `fmt`), colour normalisation, and axis labelling, and used heatmaps to visualise correlation matrices and pivoted DataFrames.
- Practised the construction of correlation heatmaps by computing pairwise correlations with `df.corr()` and passing the result to `sns.heatmap`, which is one of the most useful exploratory visualizations in any data analysis project.
- Explored Seaborn's built-in colour palettes (`deep`, `muted`, `bright`, `pastel`, `dark`, `colorblind`) and learned how to set a consistent palette for an entire notebook using `sns.set_palette`.
- Studied multi-plot grids using `sns.FacetGrid`, `sns.pairplot`, and `sns.jointplot`, which allow several related plots to be produced simultaneously for the same dataset.
- Solved a small assignment that loaded a real dataset, computed a correlation heatmap, generated overlaid distribution plots for selected numeric columns, and produced a multi-panel facet grid grouped by a categorical column.

---

## Technologies Used

- Seaborn
- Matplotlib (used as the underlying canvas by Seaborn)
- Pandas (Seaborn operates directly on DataFrames)
- NumPy (numerical operations supporting plot construction)
- Jupyter Notebook for interactive experimentation
- Visual Studio Code with the Jupyter extension
- pip and `requirements.txt`
- Git and GitHub

---

## Learnings

- Realised that Seaborn is best understood as a higher-level layer that converts common statistical plotting patterns into one-line function calls, and that anything that looks tedious to do in Seaborn is usually a sign that the underlying Matplotlib pattern is more appropriate.
- Understood the practical value of Seaborn's tidy-data convention, because almost every Seaborn function expects the data in a long, normalised format with one observation per row, which is exactly the format that Pandas operations like `melt` and `groupby` naturally produce.
- Picked up the importance of the `hue` parameter as one of Seaborn's most powerful features, because it allows a single function call to produce colour-coded multi-group visualizations that would otherwise require explicit loops and manual legend construction.
- Learned that heatmaps are an underappreciated visualization for tabular numeric data, because they convey patterns across two dimensions simultaneously through colour intensity, which is far more compact than equivalent grouped bar charts.
- Got first-hand experience of how a correlation heatmap, despite being a single line of code, is often the most informative starting point for any exploratory analysis of a numeric dataset because it immediately surfaces both expected and unexpected variable relationships.
- Realised that the choice of colour palette has both aesthetic and accessibility consequences, and that using colour-blind-friendly palettes such as Seaborn's `colorblind` option is a small effort that significantly improves the inclusivity of analytical reports.
- Observed that combining Seaborn for the heavy lifting with raw Matplotlib for final styling produces the best of both worlds, namely concise plotting code with full control over every visual detail when needed.
