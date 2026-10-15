# python-practice

A sandbox for practising Python, managed with [uv](https://docs.astral.sh/uv/).
Has its own isolated `.venv`, separate from `agents-main`.

## One-time setup

```bash
# from inside this folder
uv init --name python-practice --python 3.13 .   # creates pyproject.toml + .python-version
uv add jupyterlab ipykernel                        # creates .venv + uv.lock, installs Jupyter
```

## Launch JupyterLab

```bash
uv run jupyter lab
```

Opens in your browser. Create `.ipynb` notebooks or `.py` files here to practise.

Prefer VSCode? Just open (or create) a `.ipynb` file, then pick the **`.venv` (Python 3.13)** kernel — no server command needed.

## Install more packages

```bash
uv add pandas numpy matplotlib      # add any libraries you want
uv remove pandas                    # remove one
```

Every `uv add` updates `pyproject.toml` and `uv.lock` automatically.

## Run a Python script

```bash
uv run python main.py               # runs inside this project's .venv
```

## Everyday cheat sheet

| Task                     | Command                     |
| ------------------------ | --------------------------- |
| Start Jupyter            | `uv run jupyter lab`        |
| Add a package            | `uv add <package>`          |
| Remove a package         | `uv remove <package>`       |
| Run a script             | `uv run python <file>.py`   |
| Sync env after git pull  | `uv sync`                   |
| List installed packages  | `uv pip list`               |

> Tip: always use `uv run ...` (not bare `python`/`jupyter`) so commands use this folder's `.venv` instead of your system Python.
