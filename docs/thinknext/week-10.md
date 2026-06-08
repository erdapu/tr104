# Week 10 — Statistics and Exploratory Data Analysis

**Dates:** 10 March – 14 March 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Began the statistics and exploratory data analysis portion of the training curriculum, building on the data manipulation skills from earlier weeks and the visualization skills from the past three weeks to extract meaningful insights from real datasets.
- Studied the core concepts of descriptive statistics including measures of central tendency (mean, median, mode), measures of dispersion (range, variance, standard deviation, interquartile range), and measures of shape (skewness, kurtosis), and learned the practical interpretation of each in real-world contexts.
- Practised computing descriptive statistics using Pandas built-in methods (`mean`, `median`, `std`, `var`, `min`, `max`, `quantile`, `describe`) and observed how the `describe` method provides a quick statistical summary of every numeric column in a DataFrame.
- Studied the visual representations of distributions including histograms with bin selection, kernel density estimate curves, box plots showing the five-number summary, and violin plots that combine box and density information into a single chart.
- Worked through the standard exploratory data analysis workflow on real datasets, beginning with a structural overview using `info` and `shape`, followed by a statistical overview using `describe`, then visual exploration of distributions, and finally relationship analysis between variables.
- Studied the concept of correlation between numeric variables, including the Pearson and Spearman correlation coefficients, and computed correlation matrices using `df.corr()` with different method parameters.
- Practised visualising correlation matrices as heatmaps using Seaborn, and learned to interpret both the strength (absolute value) and direction (sign) of correlation coefficients without confusing correlation with causation.
- Worked with scatter plots for visualising the relationship between two numeric variables, and used the `hue` parameter to colour points by a categorical variable, revealing patterns that emerge only when a third dimension is considered.
- Studied the concept of outliers and the various methods for identifying them, including visual inspection through box plots, the 1.5 times interquartile range rule, and z-score-based thresholds, and learned the practical importance of deciding whether outliers should be removed, retained, or investigated further on a case-by-case basis.
- Explored grouped statistics using Pandas `groupby` combined with descriptive functions, producing per-group summaries that reveal how the distribution of a variable changes across categories.
- Solved a small EDA assignment on a public dataset (a sales dataset) that involved structural inspection, distribution analysis, correlation matrix construction, outlier identification, and a short written summary of the most interesting patterns discovered.

---

## Technologies Used

- Pandas (descriptive statistics, correlations, groupby aggregation)
- NumPy (numerical operations supporting statistical computation)
- Matplotlib and Seaborn (visualization of distributions and correlations)
- Plotly Express (interactive scatter plots for exploration)
- Jupyter Notebook for interactive exploration
- Visual Studio Code with the Jupyter extension
- pip and `requirements.txt`
- Git and GitHub

---

## Learnings

- Realised that exploratory data analysis is less about applying a fixed checklist of techniques and more about cultivating a habit of curiosity, where every observation in the data prompts a follow-up question that guides the next analytical step.
- Understood the practical importance of distinguishing between the mean and the median when summarising a distribution, because the mean is sensitive to outliers while the median is not, and quoting the wrong measure can be actively misleading in skewed data.
- Picked up the value of visualising every distribution before computing summary statistics on it, because a single number such as the mean conceals the underlying shape of the distribution, which often contains information critical to interpretation.
- Learned that correlation coefficients, despite being a single number per pair of variables, can produce very different visual patterns at the same numerical value, which is why visualising relationships through scatter plots remains essential even after the correlation matrix has been computed.
- Got first-hand experience of how the `groupby` and `describe` combination provides one of the most informative quick views of any dataset, because it surfaces both the central tendency and the spread of every numeric variable within every category in a single command.
- Realised that outlier handling is a judgement call rather than a mechanical operation, because legitimate extreme values (such as a record-breaking athlete or a major sales day) carry important information and should not be removed simply because they fall outside a statistical threshold.
- Observed that the most valuable output of an EDA session is often a small set of focused questions and hypotheses that emerge from the data, rather than the charts themselves, and that documenting these questions during the exploration is itself a deliverable worth producing.
