# Intent-to-AVM

Generate Terraform for Azure resource groups, virtual networks, and subnets from one JSON file. Intent-to-AVM validates CIDR boundaries and overlaps, then maps each environment tier to pinned Azure Verified Modules.

**[Download v0.1.0 ZIP](https://github.com/sudhakavya/intent-to-avm/releases/download/v0.1.0/intent-to-avm-v0.1.0.zip)** · [Release notes and standalone Python wheel](https://github.com/sudhakavya/intent-to-avm/releases/tag/v0.1.0)

## Quick start

Use Python 3.10 or newer. The ZIP includes the Python wheel, sample input, source, and tests. Generating Terraform works locally without Azure credentials.

On macOS or Linux, run:

```sh
workdir=$(mktemp -d)
cd "$workdir"
curl -fSL https://github.com/sudhakavya/intent-to-avm/releases/download/v0.1.0/intent-to-avm-v0.1.0.zip -o intent-to-avm.zip
unzip -q intent-to-avm.zip
cd intent-to-avm
python3 -m venv .venv
.venv/bin/python -m pip install --no-index dist/intent_to_avm-0.1.0-py3-none-any.whl
.venv/bin/intent-to-avm examples/network.json -o main.tf.json
```

On Windows, download and unzip the ZIP. Open PowerShell in the extracted `intent-to-avm` folder and run:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install --no-index dist/intent_to_avm-0.1.0-py3-none-any.whl
.\.venv\Scripts\intent-to-avm.exe examples/network.json -o main.tf.json
```

## What to expect

The sample describes `dev` and `prod` tiers. The generated `main.tf.json` contains two resource groups, two virtual networks, and two subnets per network. Each virtual network references the resource group generated for its tier.

To inspect Terraform compatibility, run `terraform init -backend=false` and `terraform validate` in the same folder with Terraform 1.12 or newer and access to the Terraform Registry. These commands initialize and validate the generated configuration without deploying resources.

If you try it on your own network layout, [open an issue](https://github.com/sudhakavya/intent-to-avm/issues/new) with the input shape, the generated result you expected, and any errors. Remove organization-specific values before sharing.

## Research

This reference implementation covers the networking subset of the [Intent-to-AVM IEEE paper](https://doi.org/10.1109/ICCIDS69108.2026.11407594). Kiran Paul Kanikaram cites Intent-to-AVM as reference [12] when discussing the design principles behind [Risk-Stratified Code Verification](https://ieeexplore.ieee.org/document/11747597).
