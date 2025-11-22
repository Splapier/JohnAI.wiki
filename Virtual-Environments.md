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