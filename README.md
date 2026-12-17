# TorchDrug Caspase-3

A molecular generation project based on compounds with reported caspase-3 activity. This repository publishes the trained TorchDrug checkpoint, its Conda environment, and training curves.

## Repository contents

| Files | Purpose |
| --- | --- |
| [`environment.yml`](environment.yml) | Pinned Conda environment |
| [`gcpn6.pkl.001`](gcpn6.pkl.001), [`.002`](gcpn6.pkl.002), [`.003`](gcpn6.pkl.003), [`.004`](gcpn6.pkl.004) | Four ordered parts of the model checkpoint |
| [`output.png`](output.png) | Loss and accuracy curves from the reported run |

## Set up the environment

The Conda file targets **Linux x86-64** and pins Python 3.8.19, TorchDrug 0.2.1, PyTorch 1.12.1, CUDA Toolkit 11.6.2, and RDKit 2022.03.5. GPU access requires a compatible NVIDIA driver.

From the repository root, run:

```bash
conda env create -f environment.yml
conda activate torchdrug-caspase3
```

Check the installation:

```bash
python - <<'PY'
from importlib.metadata import version

import torch
import torch_cluster
import torch_scatter
import torchdrug
from rdkit import rdBase

print("TorchDrug:", version("torchdrug"))
print("PyTorch:", torch.__version__)
print("CUDA build:", torch.version.cuda)
print("CUDA available:", torch.cuda.is_available())
print("RDKit:", rdBase.rdkitVersion)
PY
```

The CUDA build identifies the version PyTorch was built with. `CUDA available` reports whether PyTorch can access a GPU in the current session. TorchDrug's PyPI metadata may cause `pip check` to report `rdkit-pypi`, `fair-esm`, or `ninja` as missing because the Conda environment supplies the corresponding tools under different package names.

## Restore the checkpoint

Get all four files from the same commit and run these commands from the repository root. The combined file is a serialized pickle checkpoint. Only deserialize pickle files from sources you trust.

```bash
cat gcpn6.pkl.001 gcpn6.pkl.002 gcpn6.pkl.003 gcpn6.pkl.004 > gcpn6.pkl
printf '%s\n' 'c27ee3c0ba19177c0829c123f4feaba9f4197a725271c173315599a3f67cb1ad  gcpn6.pkl' |
  sha256sum --check
```

## Training and results

The original run used a Graph Convolutional Policy Network (GCPN) with an eight-layer Relational Graph Convolutional Network (RGCN) backbone and a hidden dimension of 256. The author curated compounds with reported caspase-3 activity from [BindingDB](https://www.bindingdb.org/). Training combined supervised learning with negative log-likelihood and reinforcement learning with proximal policy optimization. The run used an NVIDIA GeForce RTX 4070, a batch size of 16, and 500 epochs, taking approximately three hours.

![Caspase-3 model loss and accuracy curves](output.png)

The figure tracks how well the model learned its molecular graph-generation tasks. Caspase-3 inhibition and selectivity remain unverified for the generated candidates. The original training dataset and scripts are unavailable in this repository, so the environment and checkpoint alone cannot reproduce the full training run.

## References and license

- [TorchDrug molecule-generation tutorial](https://torchdrug.ai/docs/tutorials/generation.html)
- You J, Liu B, Ying R, Pande V, Leskovec J. *Graph Convolutional Policy Network for Goal-Directed Molecular Graph Generation*. Advances in Neural Information Processing Systems, 2018.
- [Apache License 2.0](LICENSE)
