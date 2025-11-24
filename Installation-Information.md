:exclamation: This mainly works on Linux (Ubuntu 24.04 LTS, other distros may work). Direct Windows support has been dropped -- only works through WSL2 OR available in the Windows-legacy branch (heavily out-of-date but technically functional-ish).

# Important Package Links

This is mostly a good reminder page for what's needed (outside of the TOML). If for any reason there is a need to exclusively install/look at specific important packages they'll be here.

----
[Flash-Attention](https://github.com/Dao-AILab/flash-attention) is required (used by ExllamaV2 and VLLM).

[PyTorch](https://pytorch.org/) required by all. Specific version depends on the individual's system.

---
[ExllamaV2](https://github.com/turboderp/exllamav2)

:information_source: Example of which wheel to use from releases. CUDA 12.8, PyTorch 2.7.0, Python 3.12 and Linux variant.
```
https://github.com/turboderp-org/exllamav2/releases/download/v0.3.1/exllamav2-0.3.1+cu128.torch2.7.0-cp312-cp312-linux_x86_64.whl
```
---

May need to install in some case:
```
python -m nltk.downloader averaged_perceptron_tagger_eng
```
---

# Package Installation
For simplicity's sake the TOML with [Poetry](https://python-poetry.org/) handles all of this.

:information_source: Poetry can be installed system wide or just within a venv itself. This is for the venv version

For individual packages:
```
uv pip install
```

For all packages with the same versions as the stable version:
```
uv pip install poetry
poetry config virtualenvs.in-project true
poetry install
```

Alternative with no dev packages use:
```
poetry install --no-dev
```

# Virtual Environments
The virtual environment simply helps to avoid package conflicts. Do note that this will take more space in the storage as each environment is its own.

---

For [uv](https://docs.astral.sh/uv/pip/environments/)

The argument --system-site-packages adds some necessary packages from the system side that are especially needed for the Gamin AI system.

```
uv venv --python 3.12 --seed --system-site-packages
```

```
source .venv/bin/activate
```
---

:information_source: This is with the default venv tool in Python.

Create env (the last `venv` is the folder name/path where the venv will be created):

```
 python3 -m venv venvRun
```

Activate env:
```
source venv/bin/activate
```

Deactivate env:
```
deactivate
```

---
