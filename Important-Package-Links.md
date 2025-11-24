# Lemao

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


# LMFAO