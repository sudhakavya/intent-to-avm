# Intent-to-AVM

Intent-to-AVM is a Python CLI for turning structured Azure networking requirements into Terraform configuration. It validates subnet boundaries and overlaps, then generates a resource group and virtual network for each environment tier using pinned Azure Verified Modules.

## Download

Download the ZIP from [the v0.1.0 release](../../releases/tag/v0.1.0). It contains the installable Python wheel, source code, an example, and tests. The wheel is also available as a standalone release asset.

After extracting the ZIP, run these commands from the `intent-to-avm` folder with Python 3.10 or newer.

```sh
python3 -m pip install --no-index dist/intent_to_avm-0.1.0-py3-none-any.whl
intent-to-avm examples/network.json -o main.tf.json
```

## Research

This reference implementation covers the networking subset of the [Intent-to-AVM IEEE paper](https://doi.org/10.1109/ICCIDS69108.2026.11407594). Kiran Paul Kanikaram cites Intent-to-AVM as reference [12] when discussing the design principles behind [Risk-Stratified Code Verification](https://ieeexplore.ieee.org/document/11747597).
