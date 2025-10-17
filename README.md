<!--
SPDX-FileCopyrightText: Johannes HAMPP <https://github.com/euronion>

SPDX-License-Identifier: MIT
-->

# Modelling hydrogen infrastructure with PyPSA - Proofs of Concept

This repository contains a collection of proof-of-concept models for simulating hydrogen infrastructure using the [PyPSA](https://pypsa.org) (Python for Power System Analysis) modelling framework.
The models demonstrate various aspects of hydrogen production, storage, and distribution within an energy system context.

The following examples are contained in the repository:
* [Discrete pipeline expansion](discrete-pipeline-expansion.ipynb): Expanding the capacity of a hydrogen pipeline in discrete steps rather than continuous capacity expansion.
* [Dual market clearing](dual-market-clearing.ipynb): Clearing of two different markets, electricity and hydrogen, on two different time resolutions.

## Running the examples

The examples are provided as Jupyter notebooks (`.ipynb` files).
To run the notebooks, you will need to have Python installed along with the required dependencies.
All dependencies are listed in `pyproject.toml`.
If you use `uv` as a package manager, you can install the dependencies by calling inside this folder:

```bash
uv sync
```

## License

This repository is licensed under the MIT License.
See the [license text](LICENSES/MIT.txt) for details.