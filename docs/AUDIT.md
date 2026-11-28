# Documentation notes

This repository organizes the October 2026 optical-tweezer Mathematica analysis, HDF5 datasets, and PyTorch classifier notebooks:
- Highlights the full Mathematica array-analysis pipeline alongside the PyTorch CNN and C4-equivariant experiments.
- Preserves the original notebooks with saved outputs under `archive/original_notebooks/` and provides clean, relative-path copies in `notebooks/`.
- Keeps Sanjay and Nico's separate Python image-processing scripts in the upstream repository rather than duplicating them here.
- Documents the missing `Export[...]` line for `atom_tricky_data.h5` in Input 31 of the saved Mathematica notebook while retaining the exported HDF5 file in `data/`.
