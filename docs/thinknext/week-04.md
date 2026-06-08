# Week 4 — NumPy: Arrays, Indexing, Broadcasting, and Vectorisation

**Dates:** 27 January – 31 January 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Began the data manipulation portion of the training curriculum with NumPy, the foundational library on which the rest of the Python data science stack is built.
- Studied the rationale behind NumPy by comparing the performance of equivalent operations using Python lists and NumPy arrays, observing how NumPy's contiguous memory layout and C-level implementation deliver order-of-magnitude speedups for numerical work.
- Installed NumPy inside the existing virtual environment using `pip install numpy` and verified the installation by importing it and printing the version.
- Practised the creation of NumPy arrays from Python lists, using factory functions (`np.zeros`, `np.ones`, `np.arange`, `np.linspace`, `np.eye`, `np.full`), and random generators (`np.random.rand`, `np.random.randint`, `np.random.randn`).
- Studied array attributes (`shape`, `dtype`, `ndim`, `size`, `itemsize`) and learned the practical importance of understanding the shape and dtype of every array before performing operations on it.
- Worked with both one-dimensional and multi-dimensional arrays, practising operations like reshaping (`reshape`, `ravel`, `flatten`), stacking (`vstack`, `hstack`, `concatenate`), and splitting (`split`, `vsplit`, `hsplit`).
- Practised array indexing and slicing extensively, including basic indexing, slice notation with step values, boolean masking for conditional selection, and fancy indexing using integer arrays.
- Studied broadcasting in depth, working through several examples where arrays of different shapes are combined in arithmetic operations, and learned the broadcasting rules that govern when two arrays are compatible.
- Explored vectorised arithmetic operations and universal functions (`np.add`, `np.subtract`, `np.multiply`, `np.divide`, `np.sqrt`, `np.exp`, `np.log`), and observed how vectorisation eliminates the need for explicit Python loops in numerical code.
- Worked with statistical aggregation functions (`np.sum`, `np.mean`, `np.median`, `np.std`, `np.var`, `np.min`, `np.max`, `np.argmin`, `np.argmax`) including the use of the `axis` parameter to aggregate along specific dimensions of a multi-dimensional array.
- Solved a small assignment that loaded a numeric dataset, performed normalisation by subtracting the column mean and dividing by the column standard deviation, and verified the result through descriptive statistics.

---

## Technologies Used

- NumPy
- Python 3 with virtual environment
- Jupyter Notebook (introduced this week for interactive experimentation)
- Visual Studio Code with Jupyter extension
- pip and `requirements.txt`
- Git and GitHub

---

## Learnings

- Realised that NumPy is not a replacement for Python lists but a specialised tool for numerical computation, and that the speed difference between NumPy arrays and Python lists is dramatic enough that any serious numeric work in Python must use NumPy.
- Understood the practical importance of paying attention to the `shape` and `dtype` of arrays at every step, because most NumPy errors trace back to shape mismatches or unexpected type promotions during arithmetic.
- Picked up the conceptual model of broadcasting as one of NumPy's most powerful features, because it allows operations on arrays of different shapes to be expressed concisely without explicit looping, which would otherwise be both verbose and slow.
- Learned that vectorisation is not just a syntactic convenience but the fundamental performance technique of the entire data science stack, and that any code that relies on Python-level loops for numerical work is leaving most of NumPy's value on the table.
- Got first-hand experience of how the `axis` parameter on aggregation functions, which initially feels confusing, becomes intuitive once the convention that `axis=0` operates down rows and `axis=1` operates across columns is internalised.
- Realised that Jupyter Notebook is an excellent tool for interactive data exploration, because it allows individual cells to be executed and re-executed independently, which makes experimenting with array operations much faster than running standalone scripts.
- Observed that NumPy's API, despite being large, is internally consistent in its naming conventions and parameter ordering, which makes it possible to predict what a new function should be called once a few patterns are known.
