# project_007_polling_gate_voltage

Python data-analysis project for polling gate voltage. Python and third-party dependencies are managed with Anaconda/Conda.

## Create the Conda environment

Open **Anaconda Prompt**, enter this project directory, and run:

```powershell
conda env create -f environment.yml
conda activate project-007-polling-gate-voltage
```

If the environment already exists, update it with:

```powershell
conda env update -n project-007-polling-gate-voltage -f environment.yml --prune
```

Register the Jupyter kernel:

```powershell
python -m ipykernel install --user `
  --name project-007-polling-gate-voltage `
  --display-name "Python (project-007-polling-gate-voltage)"
```

## Development checks

```powershell
pytest
ruff check .
ruff format --check .
```

## Project layout

- `src/polling_gate_voltage/`: reusable analysis code
- `tests/`: automated tests
- `notebooks/`: exploratory Jupyter notebooks
- `data/raw/`: immutable source data
- `data/processed/`: cleaned data for analysis
- `outputs/figures/`: generated figures
- `outputs/tables/`: generated result tables
- `outputs/logs/`: run logs
- `work_logs/codex_window_handoffs/`: Codex work records

Large datasets and generated logs are ignored by Git. Placeholder files preserve the directory structure after cloning.

## Optional environment snapshot

After the environment has been created and validated:

```powershell
conda env export > environment-lock.yml
```

`environment.yml` is the maintained portable definition. `environment-lock.yml` is an optional machine-specific snapshot.
