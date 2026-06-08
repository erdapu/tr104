# Week 3 — File I/O, Modules, Error Handling, and Virtual Environments

**Dates:** 20 January – 24 January 2026
**Location:** ThinkNext Technologies, Mohali
**Track:** Foundation & Training

---

## Tasks Done

- Continued the Python language portion of the training with topics that bridge the gap between writing standalone scripts and building real applications, namely file input/output, the module system, exception handling, and dependency isolation through virtual environments.
- Studied file handling in Python using the built-in `open` function with various modes (`r`, `w`, `a`, `r+`, `rb`, `wb`) and learned the importance of always closing file handles, either explicitly or by using the `with` context manager syntax that guarantees cleanup even in the presence of exceptions.
- Practised reading and writing both text and CSV files using the standard library, including line-by-line reading with `readline` and `readlines`, full-file reads, and writing structured output through `csv.reader` and `csv.writer`.
- Worked with JSON files using the `json` module, including `json.load` and `json.dump` for file operations and `json.loads` and `json.dumps` for string operations, observing how Python dictionaries naturally serialise to JSON.
- Studied the Python module system in depth, covering the `import` statement, selective imports with `from ... import ...`, module aliasing with `as`, the role of `__name__ == "__main__"`, and the difference between absolute and relative imports.
- Learned how to organise Python code into packages by creating directory structures with `__init__.py` files, and understood how Python locates modules through the `sys.path` mechanism.
- Explored exception handling using `try`, `except`, `else`, and `finally` blocks, and learned how to catch specific exceptions (`ValueError`, `KeyError`, `FileNotFoundError`) rather than catching the bare `Exception` class which is considered poor practice.
- Practised raising custom exceptions using the `raise` keyword and defining custom exception classes by subclassing the built-in `Exception` class, useful for application-specific error conditions.
- Set up Python virtual environments using the built-in `venv` module to isolate dependencies for each daily exercise, and used `pip install` and `pip freeze > requirements.txt` to manage and document third-party packages.
- Installed a few commonly used packages such as `requests` for HTTP calls and used them within an isolated virtual environment to verify that the isolation actually worked as documented.

---

## Technologies Used

- Python 3 standard library — `open`, `csv`, `json`, `os`, `sys`, `pathlib`
- `venv` module for virtual environment management
- pip and `requirements.txt` for dependency management
- `requests` library (installed inside virtual environment for practice)
- Visual Studio Code with Python and Pylance extensions
- Git and GitHub

---

## Learnings

- Realised that the `with` context manager syntax for file handling is not merely a stylistic shortcut but a guarantee of resource cleanup even when exceptions occur mid-operation, which is impossible to achieve reliably with manual `close` calls.
- Understood the practical importance of catching specific exceptions rather than the bare `Exception` class, because catching too broadly silently masks bugs that should have been allowed to propagate and be diagnosed.
- Picked up the value of the module and package system as the foundation of Python's code organisation, because every non-trivial Python project beyond a single script depends on splitting code across multiple files and importing carefully.
- Learned that the `if __name__ == "__main__"` idiom, which initially looks cryptic, has a clear practical purpose of distinguishing between code that should run only when the file is executed directly versus code that should run when the file is imported.
- Got first-hand experience of why virtual environments are essential in Python development, particularly because different projects on the same machine often require different versions of the same package, which is impossible to satisfy with a single global Python installation.
- Realised that the standard `requirements.txt` workflow, despite being simple, is the foundation on which all Python deployment relies, including cloud platforms that read this file to recreate the production environment.
- Observed that the Python standard library is exceptionally rich, and that many tasks that would require third-party packages in other languages (like CSV parsing, JSON serialisation, or HTTP requests in the form of `urllib`) are already available without any additional installation.
