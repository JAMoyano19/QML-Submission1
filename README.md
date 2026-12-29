# Transverse-Field Ising Model

This repository contains the simulations and analysis carried out for the study of the one-dimensional transverse-field Ising model using the Density Matrix Renormalization Group (DMRG) method.

The simulations are implemented in Python using the [Quimb](https://quimb.readthedocs.io/) tensor network library.

## Repository structure

- `notebook.ipynb`: Main Jupyter notebook containing the implementation, simulations and analysis of the results.
- `data/`: Numerical results obtained from the simulations.
- `figures/`: Figures generated during the analysis.
- `requirements.txt`: Python dependencies required to run the notebook.

## Requirements and execution

Install the required dependencies using:

```bash
pip install -r requirements.txt
```

Then, open `notebook.ipynb` using Jupyter Notebook or JupyterLab and run the cells in order.

## Reproducibility

The notebook contains the complete workflow, from the definition of the model and DMRG simulations to the analysis and visualization of the results. Running all cells in order allows the numerical results and figures stored in `data/` and `figures/` to be regenerated.