# Week 7 — Matplotlib: Figures, Axes, and Plotting Basics

**Dates:** 17 February – 21 February 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Began the data visualization portion of the training curriculum with Matplotlib, the foundational plotting library on which most of the Python visualization ecosystem is built.
- Studied the rationale for learning Matplotlib first by understanding that almost every other visualization library, including Seaborn and Pandas plotting, ultimately produces Matplotlib figures internally, which means that knowing Matplotlib enables fine-grained control over plots produced by any of those higher-level libraries.
- Installed Matplotlib inside the existing virtual environment using `pip install matplotlib` and verified the installation by importing it as the conventional alias `plt` in a Jupyter notebook.
- Studied the Matplotlib object model, which centres on two key concepts: the Figure (the overall window or canvas) and the Axes (the individual plot region inside the figure), and learned the difference between the implicit pyplot interface and the explicit object-oriented interface.
- Practised the basic plotting workflow by creating simple line plots using `plt.plot`, customising line colours, line styles, and markers using both the shorthand format strings and the full keyword arguments.
- Worked through the standard chart types including line plots (`plt.plot`), bar charts (`plt.bar` and `plt.barh`), histograms (`plt.hist`), scatter plots (`plt.scatter`), and pie charts (`plt.pie`), and learned which chart type is appropriate for which kind of underlying data.
- Practised customising every aspect of a plot including titles (`plt.title`, `ax.set_title`), axis labels (`plt.xlabel`, `plt.ylabel`, `ax.set_xlabel`, `ax.set_ylabel`), tick locations and labels (`plt.xticks`, `plt.yticks`), grid lines (`plt.grid`), and legends (`plt.legend` with the `loc` parameter).
- Studied subplots in depth using both `plt.subplots` and `plt.subplot`, and learned how to compose multi-panel figures with shared axes, custom spacing using `plt.tight_layout`, and nested grid layouts using `gridspec`.
- Worked with figure styling including colour cycles, colour maps, transparency through the `alpha` parameter, line widths, marker sizes, and the use of `plt.style.use` to apply pre-built themes such as `seaborn`, `ggplot`, and `dark_background`.
- Practised saving figures to disk using `plt.savefig` with various output formats (PNG, PDF, SVG) and DPI settings, learning the practical importance of vector formats for publication-quality plots and raster formats for screen display.
- Solved a small assignment that loaded a CSV dataset, performed basic aggregation using Pandas, and produced a multi-panel figure with line, bar, and histogram visualizations.

---

## Technologies Used

- Matplotlib
- Pandas (for data loading and aggregation feeding into plots)
- NumPy (for numeric array generation in synthetic plotting examples)
- Jupyter Notebook for interactive experimentation
- Visual Studio Code with the Jupyter extension
- pip and `requirements.txt`
- Git and GitHub

---

## Learnings

- Realised that Matplotlib's API has two distinct styles, the older pyplot-based functional style and the newer object-oriented style based on Figure and Axes objects, and that mastering the object-oriented style is essential for any non-trivial plotting work because it gives precise control over every element of the figure.
- Understood the practical importance of distinguishing between the Figure and the Axes objects, because most beginners mix them up initially, which leads to confusing errors when trying to customise specific parts of a multi-panel plot.
- Picked up the value of pre-built style sheets through `plt.style.use`, because changing a single line at the top of a notebook can transform the visual appearance of every subsequent plot without modifying the plotting code itself.
- Learned that subplot composition is one of Matplotlib's most powerful features, because it allows multiple related visualizations to be displayed together in a single figure for direct comparison, which is essential for analytical reporting.
- Got first-hand experience of how the choice of chart type fundamentally affects what the viewer can perceive in the data, and that selecting the wrong chart type for the wrong kind of data can be misleading or actively unhelpful.
- Realised that Matplotlib, despite its sometimes verbose API, gives a level of control over plot appearance that no higher-level library can match, which is why it remains the foundation of the Python visualization stack despite being decades old.
- Observed that saving figures with the correct DPI and format matters significantly for downstream use, because a low-DPI PNG that looks fine in a notebook will look unacceptably blurry in a printed report or presentation slide.
