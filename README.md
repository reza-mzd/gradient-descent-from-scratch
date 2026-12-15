# Linear regression with gradient descent

[Open the executed notebook](gradient_descent.ipynb) to see the NumPy implementation, the sum of squared errors (SSE) at each iteration, and the fitted line. The notebook generates its own data and includes both plots.

To rerun the notebook, extract the ZIP and open a terminal in the folder containing `gradient_descent.ipynb`. Use **Python 3.12 or newer** and choose one of the methods below. Both save the new output to `results.ipynb` and leave the original notebook unchanged.

## Option 1 — pip

Create and activate a virtual environment using the commands for your system.

**Linux or macOS**

```sh
python3 -m venv .venv
. .venv/bin/activate
```

**Windows (Command Prompt)**

```bat
py -3 -m venv .venv
.venv\Scripts\activate.bat
```

Then run these commands in the same terminal to install the pinned dependencies and execute the notebook.

```sh
python -m pip install -r requirements.txt
jupyter execute --output=results.ipynb gradient_descent.ipynb
```

## Option 2 — uv

If you have `uv` installed, it can create `.venv` and install the versions recorded in `uv.lock` automatically.

```sh
uv sync --locked
uv run --locked jupyter execute --output=results.ipynb gradient_descent.ipynb
```

With the included random seed, the SSE drops from 2333.18 to 95.89 after 94 updates.
