<!-- .github/copilot-instructions.md - guidance for AI coding agents -->
# Copilot instructions — mlProject

Purpose: give concise, actionable guidance so an AI coding agent can be productive in this repository.

- **Big picture**: This is a small Python package. Package code lives under `src/`. Project metadata and packaging use `setup.py` in the repo root. Dependencies are listed in `requirements.txt`.

- **Discoverable structure**:
  - Package root: `src/` (contains `__init__.py`). Edits to package modules should go here.
  - Installer: `setup.py` uses `find_packages()` and `install_requires=get_requirements('requirements.txt')`.
  - Requirements: `requirements.txt` lists runtime libs (numpy, pandas, scikit-learn, matplotlib).

- **Important project-specific behaviours**:
  - `setup.py` reads `requirements.txt` and explicitly removes the literal `-e .` entry if present. If you see `-e .` in `requirements.txt`, the installer code will strip it before passing to `install_requires`.
  - `find_packages()` is used without `package_dir`, so a package directory named `src` with an `__init__.py` becomes an importable package named `src`. Be aware imports will be `import src` unless package names are refactored.

- **Common tasks & commands (copyable)**:
  - Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
  - Install package in editable mode:
    ```bash
    pip install -e .
    ```
  - Quick import check in Python:
    ```bash
    python -c "import src; print(src.__file__)"
    ```

- **What to look for when changing code**:
  - If adding a new module, put it in `src/` and ensure `src/__init__.py` exports the public API you expect.
  - If you rename or relocate `src/`, also update `setup.py` (consider adding `package_dir={'': 'src'}` and using `find_packages('src')`).
  - When updating dependencies, edit `requirements.txt`. Note `setup.py` will parse that file at install time.

- **Testing & CI**:
  - No tests or CI configuration were found in the repository root. Expect manual verification (install + import) unless new test scaffolding is added.

- **Integration points & external deps**:
  - Runtime libs: `numpy`, `pandas`, `scikit-learn`, `matplotlib` (from `requirements.txt`). No external services or APIs discovered.

- **Examples from this repo**:
  - Package loader: `setup.py` — see the `get_requirements()` helper which strips `-e .`.
  - Entry package: `src/__init__.py` (currently empty) — update this to expose package-level symbols.

- **When merging an existing `.github/copilot-instructions.md`**:
  - Preserve any repository-specific notes. Add or update the bullets above where they differ.

If anything here is unclear or missing (CI commands, tests, or expected import paths), tell me which area to expand and I will iterate.
