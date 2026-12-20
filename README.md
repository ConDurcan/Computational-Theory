# Computational Theory

This repository contains a Jupyter notebook for a computational theory assessment. The notebook explores representations of SHA-256 data and implements a small, from-scratch SHA-256 digest function.

## Contents

- `problems.ipynb` - assessment notebook containing explanations, demonstrations, and the SHA-256 implementation.

## Requirements

- Python 3.10 or newer
- NumPy
- Jupyter Notebook

## Setup

From the repository root, create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

On Windows, activate the environment with:

```powershell
.venv\Scripts\activate
```

## Run the Notebook

Start Jupyter from the repository root:

```bash
jupyter notebook
```

Open `problems.ipynb`, then use **Run All** or run the cells from top to bottom. The notebook uses NumPy for unsigned 32-bit values and Python's standard library for the other examples.

The SHA-256 section includes a test loop that compares the implementation's output with `hashlib.sha256` for empty, short, boundary-length, Unicode, and longer byte messages.
