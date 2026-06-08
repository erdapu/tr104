# Week 11 — EDA on Real Datasets and Data Storytelling

**Dates:** 17 March – 21 March 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Continued the statistics and exploratory data analysis portion of the curriculum by moving from synthetic exercises to full-scale exploratory analysis on real-world public datasets, with emphasis on the practice of data storytelling.
- Worked through end-to-end EDA on three different public datasets across the week, namely a movies dataset (with attributes such as title, genre, budget, revenue, ratings, and release year), a road accidents dataset, and a global cost-of-living dataset, each chosen to expose a different category of analytical challenge.
- Studied the structured EDA workflow in depth, beginning with a problem framing step where one or more analytical questions are formulated before any code is written, followed by data loading, structural inspection, cleaning, univariate analysis, bivariate analysis, multivariate analysis, and a synthesis step that summarises the findings.
- Practised problem framing by writing short question statements for each dataset such as ``which genres consistently produce the highest return on investment'' for the movies dataset, and observed how having a clear question changes the analysis significantly compared to undirected exploration.
- Applied the data cleaning skills from Week 6 to handle dataset-specific quirks including inconsistent date formats, currency strings with embedded symbols and commas, multi-value categorical columns (such as genre lists), and significant missing-value patterns concentrated in particular columns.
- Performed univariate analysis on every important column of each dataset, producing distributions for numeric columns and value counts for categorical columns, and learned to identify whether each variable was approximately normal, skewed, multimodal, or dominated by a few categories.
- Performed bivariate analysis through scatter plots, grouped box plots, and contingency tables to study the relationship between pairs of variables, with particular attention to the relationship between candidate explanatory variables and the analytical question of interest.
- Performed multivariate analysis using correlation heatmaps, faceted scatter plots, and grouped bar charts to study how three or more variables interact, and learned to use the `hue` parameter of Seaborn and Plotly Express to introduce a third dimension into a two-dimensional plot.
- Studied the principles of data storytelling, including the importance of focused chart titles that state the conclusion rather than just describing the axes, the use of annotation to direct the reader's attention to specific data points, and the construction of a sequence of charts that build toward a coherent narrative.
- Practised writing short analytical notes alongside each major chart, explaining what the chart shows, why it matters in the context of the framing question, and what follow-up question it prompts, which together transform a notebook from a collection of charts into a coherent analytical report.
- Solved a small assignment that required selecting one of the three datasets, formulating an analytical question, performing the full EDA workflow, and producing a final notebook with at least five charts, each accompanied by a written interpretation, leading to a one-paragraph conclusion.

---

## Technologies Used

- Pandas (full cleaning and aggregation pipeline)
- NumPy (numerical operations supporting statistical computation)
- Matplotlib, Seaborn, and Plotly Express (visualization across all three libraries)
- Jupyter Notebook for interactive exploration and final report production
- Markdown cells within Jupyter for written analytical narrative
- Visual Studio Code with the Jupyter extension
- pip and `requirements.txt`
- Git and GitHub

---

## Learnings

- Realised that the most important step in any EDA project is the problem framing that happens before any code is written, because a clear analytical question dramatically narrows the scope of the analysis and prevents the common pitfall of producing dozens of unrelated charts that fail to add up to a coherent conclusion.
- Understood the practical difficulty of working with real-world datasets compared to the curated examples used in earlier weeks, because every real dataset has its own set of inconsistencies, missing-value patterns, and edge cases that require specific cleaning code rather than a generic recipe.
- Picked up the value of a structured analytical workflow (framing, loading, cleaning, univariate, bivariate, multivariate, synthesis), because following the structure prevents both the omission of important steps and the temptation to jump straight to the most visually appealing charts.
- Learned that the choice of chart title is itself an analytical decision, because a title that states the conclusion (such as ``Action films deliver the highest median return on investment'') is far more useful to a reader than a descriptive title (such as ``ROI by Genre'').
- Got first-hand experience of how data storytelling differs from data exploration, because the order, framing, and narrative structure of an analytical report matters as much as the underlying analysis, and good storytelling makes the same findings significantly more persuasive.
- Realised that multi-value categorical columns (such as a movie's genre list) require special handling, because they cannot be analysed directly through standard groupby operations and must first be exploded into a long-format DataFrame using `df.explode()`.
- Observed that performing EDA on three different datasets in one week revealed how transferable the underlying skills are across domains, because the same conceptual workflow (frame, clean, distribute, relate, summarise) applied with equal effectiveness to movies, accidents, and cost-of-living data.
