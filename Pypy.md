# Publish a Python Package to PyPI (Manual Process)

This guide explains how we build and upload the package to PyPI **by hand**, using the provided `Makefile`.

> Directory layout assumed: the distributable Python project lives in `./python/` and the generated parser code is written into `./python/uvl`.

## 1) Prerequisites (run once per machine)

Install Python and the tools we use. From the repository root:

```bash
# Install all required dev tools (ANTLR, Python build chain, Twine, etc.)
make dev
```

This installs:

* `antlr4-tools` and `antlr4-python3-runtime` (so the `antlr4` CLI is available),
* `setuptools`, `wheel`, `build` (to create distributions),
* `twine` (to upload to PyPI).

> If `antlr4` is not found after `make dev`, ensure `~/.local/bin` is on your `PATH` (or your OS equivalent).

## 2) (Optional) Clean previous builds

```bash
make clean
```

This removes old build artifacts and previously generated parser files (keeps `UVLCustomLexer.py` and `main.py` intact).

## 3) Generate the Python parser

```bash
make python_parser
```

This runs ANTLR over the grammar files (in `uvl/Python`) and writes the generated code into `python/uvl`.

## 4) Bump the version

Before building, **update the version** so PyPI accepts a new release.
Where you change it depends on your project setup inside `./python/`:

* We you use **`setup.py`** , update the version there.

> PyPI **rejects** uploads with a version that already exists, so always bump (`X.Y.Z → X.Y.(Z+1)`).

## 5) Build the distributions (wheel + sdist)

From repo root:

```bash
make python_prepare_package
```

This runs:

```bash
cd python && python3 -m build
```

Result: files appear under `python/dist/`, typically:

* `yourpkg-X.Y.Z-py3-none-any.whl`
* `yourpkg-X.Y.Z.tar.gz`

You can validate the metadata (recommended):

```bash
twine check python/dist/*
```

## 6) (Recommended) Test upload to TestPyPI

Create or export credentials for TestPyPI. Two common options:

**Environment variables:** 

```bash
export TWINE_USERNAME="__token__"
export TWINE_PASSWORD="thisisapassword."
python -m twine upload \
  --repository-url https://test.pypi.org/legacy/ \
  python/dist/*
```

Then run:

```bash
python -m twine upload --repository testpypi python/dist/*
```

### Verify installation from TestPyPI

Use a clean or virtual environment to avoid mixing indices:

```bash
python -m venv .venv-test
source .venv-test/bin/activate  # Windows: .venv-test\Scripts\activate
python -m pip install --upgrade pip

# Replace YOUR_PKG_NAME with your published name on (Test)PyPI
python -m pip install --index-url https://test.pypi.org/simple/ \
  --extra-index-url https://pypi.org/simple \
  YOUR_PKG_NAME
```

Import and sanity-check:

```python
python -c "import YOUR_IMPORT_NAME; print(YOUR_IMPORT_NAME.__version__)"
```

> `YOUR_PKG_NAME` is the name users `pip install`.
> `YOUR_IMPORT_NAME` is the top-level import (often the same, but not always).

## 7) Upload to PyPI (production)

When you’re satisfied with TestPyPI, upload to the real PyPI.

**With environment variables:**

```bash
export TWINE_USERNAME="put yours"
export TWINE_PASSWORD="put yours"

python -m twine upload python/dist/*
```

## 8) Verify the release

In a fresh environment:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install YOUR_PKG_NAME
python -c "import YOUR_IMPORT_NAME; print(YOUR_IMPORT_NAME.__version__)"
```

---

## Troubleshooting & Tips

* **HTTP 400 / “File already exists”**
  You didn’t bump the version. Increase it and rebuild.

* **HTTP 403 / “Invalid or non-existent authentication”**
  Check the token, that you used `__token__` as the username, and that you’re pointing to the correct repository URL (PyPI vs TestPyPI).

* **Missing `antlr4` command**
  Ensure `make dev` completed and your PATH includes the script location (often `~/.local/bin`).
  `python -m antlr4` is another fallback on some setups.

* **Broken sdist/wheel**
  Run `twine check python/dist/*`. Make sure `pyproject.toml` or `setup.cfg/setup.py` correctly lists package data, includes generated files under `python/uvl`, and excludes temp files.

* **Clean rebuild**

  ```bash
  make clean
  make python_parser
  make python_prepare_package
  ```

---

## Quick command recap

```bash
# One-time setup
make dev

# Each release
make clean
make python_parser
# (bump version in setup.py)
make python_prepare_package
twine check python/dist/*

# Optional: TestPyPI
export TWINE_USERNAME="__token__"
export TWINE_PASSWORD="pypi-<TEST_PYPI_TOKEN>"
python -m twine upload --repository-url https://test.pypi.org/legacy/ python/dist/*

# Production PyPI
export TWINE_USERNAME="__token__"
export TWINE_PASSWORD="pypi-<PYPI_TOKEN>"
python -m twine upload python/dist/*
```
