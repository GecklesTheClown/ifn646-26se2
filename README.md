# PIFN646 Biomedical Data Science (Supplementary Repo) 

## What is Pixi?

[Pixi](https://pixi.sh) is a fast, cross-platform package and environment manager for Python/R/conda-forge and PyPI packages. It reads a `pixi.toml` (or `pyproject.toml`) manifest and creates a reproducible, lockfile-based environment per project — no manual `conda activate` juggling.

## Installing Pixi

**Linux / macOS:**
```bash
curl -fsSL https://pixi.sh/install.sh | bash
```

**Windows (PowerShell):**
```powershell
iwr -useb https://pixi.sh/install.ps1 | iex
```

Verify it installed:
```bash
pixi --version
```

## Setting up the environment

From the project root (where `pixi.toml` lives):
```bash
pixi install
```
This resolves and downloads all dependencies into a local `.pixi/` folder based on the lockfile, so everyone on the project gets the exact same environment.

To add a new dependency:
```bash
pixi add <package-name>
```

## Running Python files

Run a script inside the project environment without manually activating anything:
```bash
pixi run python your_script.py
```

Or drop into an activated shell for interactive work:
```bash
pixi shell
python your_script.py
```

If the project defines a named task (in `pixi.toml` under `[tasks]`), run it directly:
```bash
pixi run <task-name>
```
