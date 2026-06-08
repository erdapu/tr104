# Week 5 — Pandas: Series, DataFrames, Indexing, and Selection

**Dates:** 3 February – 7 February 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Continued the data manipulation portion of the training curriculum with Pandas, the library built on top of NumPy that introduces labelled data structures and is the workhorse of every data analytics workflow in Python.
- Studied the rationale behind Pandas by comparing it with raw NumPy arrays, observing how the addition of row and column labels transforms numerical computation into a much more expressive form of data analysis that mirrors how spreadsheets and databases think about tabular data.
- Installed Pandas inside the existing virtual environment using `pip install pandas` and verified the installation by importing it alongside NumPy in a Jupyter notebook.
- Studied the Pandas Series data structure, which represents a one-dimensional labelled array, and practised creating Series objects from Python lists, NumPy arrays, and dictionaries, with explicit and automatic index assignment.
- Worked extensively with the DataFrame data structure, which represents a two-dimensional labelled table, and created DataFrames from dictionaries of lists, lists of dictionaries, NumPy arrays, and CSV files.
- Practised loading real CSV files using `pd.read_csv` and explored common parameters such as `sep`, `header`, `index_col`, `usecols`, `dtype`, `parse_dates`, and `na_values` that control how the file is interpreted.
- Studied the various ways of inspecting a DataFrame, including `head`, `tail`, `info`, `describe`, `shape`, `columns`, `index`, `dtypes`, and `memory_usage`, and learned the practical importance of always inspecting a freshly loaded DataFrame before performing analysis.
- Worked with column selection using both attribute-style (`df.column_name`) and bracket-style (`df["column_name"]`) access, and learned when each style is preferable based on the column name characters and the operation context.
- Practised row and column selection using the label-based `.loc` accessor and the position-based `.iloc` accessor, and learned the precise difference between the two through several hands-on exercises that highlight subtle bugs that arise when they are confused.
- Studied boolean indexing in Pandas, which is conceptually similar to NumPy boolean masking but operates on labelled rows, and used it to filter DataFrames based on single conditions, combined conditions with `&` and `|`, and membership tests with `isin`.
- Explored the `query` method as an alternative to bracket-based boolean filtering, which provides a more readable string-based query syntax for complex conditions.
- Solved a small assignment that loaded a public CSV dataset, inspected its structure, selected subsets using `.loc` and `.iloc`, and computed descriptive statistics on filtered subsets.

---

## Technologies Used

- Pandas
- NumPy (used alongside Pandas for numerical operations)
- Jupyter Notebook for interactive exploration
- Visual Studio Code with the Jupyter extension
- pip and `requirements.txt`
- Git and GitHub

---

## Learnings

- Realised that Pandas is best understood as NumPy plus row and column labels, and that almost every Pandas operation has a NumPy equivalent that operates on the underlying values without the labels.
- Understood the practical importance of distinguishing between `.loc` and `.iloc` at every step, because mixing them silently produces incorrect results that look superficially valid, which is one of the most common sources of bugs in Pandas code.
- Picked up the value of always inspecting a DataFrame immediately after loading using `info` and `head`, because the shape, dtypes, and the presence of unexpected missing values must be known before any meaningful analysis can begin.
- Learned that the choice between attribute-style and bracket-style column access has real consequences, because attribute-style only works for column names that are valid Python identifiers, while bracket-style works universally and is required for column names with spaces or special characters.
- Got first-hand experience of how boolean indexing in Pandas dramatically simplifies the expression of multi-criteria filtering, replacing what would otherwise require nested loops with clean, declarative one-liners.
- Realised that loading a CSV correctly is often half the battle in data analysis, because the choice of parameters such as `parse_dates`, `dtype`, and `na_values` determines whether subsequent operations will be straightforward or fraught with type coercion problems.
- Observed that the Pandas documentation, while large, is exceptionally well-organised, and that the official user guide is the single best resource for understanding the rationale behind specific design choices in the library.
