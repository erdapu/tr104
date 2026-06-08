# Week 6 — Pandas: Cleaning, Missing Values, GroupBy, and Merging

**Dates:** 10 February – 14 February 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Continued the Pandas portion of the training curriculum with the most practically important topics in real-world data analysis, namely cleaning messy data, handling missing values, performing aggregations through `groupby`, and combining multiple datasets through merging and joining.
- Studied the various sources of messy data in real-world datasets, including inconsistent column naming, mixed data types within the same column, leading and trailing whitespace, inconsistent string casing, and duplicate rows.
- Practised renaming columns using the `rename` method with a dictionary mapping, and learned the difference between in-place modification and returning a new DataFrame through the `inplace` parameter.
- Worked with string-based column cleaning using the `str` accessor on Series objects, including `str.strip`, `str.lower`, `str.upper`, `str.replace`, `str.contains`, and `str.split`, which together cover the vast majority of string cleaning tasks.
- Studied the various ways missing values are represented in Pandas (`NaN`, `None`, `NaT`), and practised the standard missing-value workflow including detection using `isna` and `notna`, removal using `dropna`, and replacement using `fillna` with constants, column means, medians, or forward and backward fill.
- Practised type conversion using the `astype` method to coerce columns between integer, float, string, category, and datetime types, and learned how to use `pd.to_numeric` and `pd.to_datetime` for more robust conversion with error handling.
- Studied the `groupby` operation in depth, working through the split-apply-combine pattern that underpins all aggregation in Pandas, and practised aggregations using built-in functions (`sum`, `mean`, `count`, `min`, `max`, `std`, `var`) as well as custom functions passed via the `agg` method.
- Worked with multi-column grouping and multi-aggregation, where a `groupby` is performed on multiple columns simultaneously and several aggregations are applied per group, producing a multi-indexed result that requires careful handling.
- Explored pivot tables using `pd.pivot_table` and cross-tabulations using `pd.crosstab`, both of which are special cases of `groupby` with a more spreadsheet-like syntax.
- Studied merging and joining of DataFrames using `pd.merge` with the various join types (`inner`, `left`, `right`, `outer`) and the `on`, `left_on`, `right_on` parameters, and learned how merging mirrors the join operations of relational databases.
- Worked with concatenation using `pd.concat` for stacking DataFrames vertically or horizontally, and learned when concatenation is appropriate versus when a proper merge is required.
- Solved a small assignment that loaded two related CSV files, cleaned both independently, merged them on a common key, performed grouped aggregation, and saved the result back to a CSV file.

---

## Technologies Used

- Pandas (cleaning, missing values, `groupby`, merging)
- NumPy for type coercion and numerical handling of missing values
- Jupyter Notebook for interactive exploration
- Visual Studio Code with the Jupyter extension
- pip and `requirements.txt`
- Git and GitHub

---

## Learnings

- Realised that data cleaning typically consumes a larger share of a data analyst's time than the actual analysis, and that investing time in writing clear, reusable cleaning code pays back many times over the duration of a project.
- Understood the practical importance of distinguishing between the different representations of missing data in Pandas, because operations that silently propagate `NaN` values can produce results that look correct but are subtly wrong.
- Picked up the value of the `str` accessor as a vectorised alternative to writing Python loops over string columns, because vectorised string operations are both faster and more readable than the equivalent loop-based code.
- Learned that the split-apply-combine pattern underlying `groupby` is one of the most powerful conceptual frameworks in all of data analysis, and that almost every aggregation task can be expressed cleanly through some variation of it.
- Got first-hand experience of how `merge` operations in Pandas mirror SQL joins almost exactly, which makes the transition between SQL and Pandas natural for anyone familiar with relational databases.
- Realised that the choice of join type (`inner`, `left`, `right`, `outer`) has significant consequences for the size and meaning of the resulting DataFrame, and that the default `inner` join silently drops rows that have no match on the other side, which can lead to data loss if not anticipated.
- Observed that performing meaningful work on real-world data quickly reveals weaknesses in any cleaning pipeline, and that defensive coding (checking for duplicates, validating types, asserting expected row counts) is essential to producing reliable analytical results.
