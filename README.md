# nanoGPT

Char-level transformer built along Karpathy's "Let's build GPT" walkthrough,
trained on tinyshakespeare.

## Running the notebook

This project uses the shared environment at `~/.venvs/main`; `.venv` here is a
symlink to it, so PyCharm and VS Code pick it up automatically.

```bash
cd ~/Projects/ml/nanoGPT
jupyter lab gpt.ipynb
```

Select the kernel **Python 3.12 (main)** if prompted.

The first cell downloads `input.txt` only if it is missing, so re-running it is safe.

## Verified

All 18 cells execute clean on Python 3.12.3 / torch 2.13.0+cu130.
Training loss falls 4.69 -> 2.38 over 10,000 steps.
