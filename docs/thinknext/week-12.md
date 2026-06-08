# Week 12 — EDA Mini-Project and Consolidation

**Dates:** 24 March – 28 March 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Dedicated the full week to a self-directed mini-project that consolidated all the skills accumulated through the first eleven weeks of the training, namely Python programming, NumPy and Pandas data manipulation, Matplotlib, Seaborn, and Plotly Express visualization, and the structured exploratory data analysis workflow practised in the previous week.
- Selected the Indian Premier League (IPL) cricket dataset as the basis for the mini-project, choosing it from a list of suggested public datasets because of its rich combination of numeric, categorical, and temporal attributes, its multi-year coverage, and the natural availability of meaningful analytical questions.
- Spent the first day on problem framing by listing potential analytical questions such as which teams have been most successful over the years, which players have been most consistent across seasons, how team performance varies by venue and toss decisions, and how the run-scoring rate has evolved across IPL editions.
- Selected the most interesting three questions for the mini-project and committed to producing a focused analytical report rather than an undirected exploration of every possible angle.
- Spent the second day on data loading and cleaning, including handling missing values in the venue and player columns, parsing match dates into proper datetime values, normalising team names that had changed over the years (such as Delhi Daredevils to Delhi Capitals), and producing a clean working DataFrame that would serve as the foundation for the rest of the analysis.
- Spent the third day on the analytical body of the project, producing univariate distributions for runs, wickets, and run rates, bivariate analysis of team versus opponent outcomes, and multivariate analysis combining team, venue, and toss decision into faceted visualizations.
- Spent the fourth day on visualization refinement and narrative construction, replacing default chart titles with concrete conclusions, adding annotations to highlight specific records and milestones, choosing a consistent colour palette across all charts, and writing analytical notes alongside every visualization.
- Spent the final day on the synthesis section of the report, which summarised the three analytical findings, acknowledged the limitations of the analysis (such as the use of only league-stage data and the lack of player-level economic statistics), and proposed two follow-up questions that the current analysis surfaced but did not answer.
- Presented the completed mini-project to the training mentor and the rest of the batch on the last day of the week, demonstrating the structured workflow, the analytical findings, and the visual storytelling principles applied throughout.
- Received feedback from the mentor on the report, including suggestions to improve chart annotation density, to use shorter axis labels for tighter visual presentation, and to invest more time in the synthesis section because the conclusions are often the only part of a report that non-technical readers will read carefully.
- Committed the complete mini-project notebook to the personal GitHub repository as a tangible artefact of the foundation phase of the training, useful both for future reference and as a portfolio piece.

---

## Technologies Used

- Pandas (full data cleaning, aggregation, and merging pipeline)
- NumPy (numerical operations supporting analysis)
- Matplotlib, Seaborn, and Plotly Express (visualization across all three libraries)
- Jupyter Notebook for interactive analysis and final report production
- Markdown cells within Jupyter for written analytical narrative
- Visual Studio Code with the Jupyter extension
- pip and `requirements.txt`
- Git and GitHub

---

## Learnings

- Realised that consolidating an entire phase of training through a single end-to-end project produces a fundamentally different kind of understanding than working through individual topic-specific exercises, because the project forces decisions about how the skills fit together rather than how each one works in isolation.
- Understood the practical value of spending the first day on problem framing alone, because the analytical questions chosen on day one determined the focus of every subsequent activity, and choosing a poorly-framed question would have wasted the rest of the week.
- Picked up the importance of normalising historical naming inconsistencies in time-series datasets, because cricket teams, like companies, undergo rebrandings and acquisitions, and treating ``Delhi Daredevils'' and ``Delhi Capitals'' as separate entities would have produced misleading multi-year trend charts.
- Learned that the synthesis section of an analytical report is often more valuable than the analytical body itself, because it is where the analyst takes responsibility for stating what the data means rather than merely presenting what it shows.
- Got first-hand experience of how a mentor's feedback can identify weaknesses that are difficult to see from the inside, particularly around chart density, label length, and narrative tightness, all of which are choices that look correct to the author but feel wrong to a fresh reader.
- Realised that limitations sections are not a weakness of an analytical report but a strength, because acknowledging what the analysis cannot answer prevents the reader from over-interpreting the findings and demonstrates analytical maturity.
- Observed that presenting the project to peers reinforced the learning significantly, because the act of explaining the work out loud required the work to be understood at a depth that silent submission to a mentor would not have demanded.
