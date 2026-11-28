# Running the code

## Python classifiers
From the repository root:
```bash
python -m venv .venv
# Activate .venv using your operating system's command.
python -m pip install -r requirements.txt
cd notebooks
jupyter lab
```
Run `atom_cnn.ipynb` or `atom_c4_enn.ipynb` in a fresh kernel from `notebooks/`. Both load `../data/atom_train_data.h5`; the second cell of `atom_cnn.ipynb` also evaluates `../data/atom_tricky_data.h5`. `atom_c4_enn.ipynb` saves its checkpoint under `notebooks/models/`.

The notebooks use PyTorch, `h5py`, `tqdm`, and `e2cnn`, and automatically use CUDA if available (otherwise CPU). Note that `e2cnn` is an older library and may require minor compatibility tweaks with recent PyTorch/NumPy versions.

## Mathematica analysis
Open [tweezer_array_preparation.nb](../mathematica/tweezer_array_preparation.nb) in Mathematica. Before re-running from raw camera frames, update the hardcoded local directory path, frame count (300), image width (140), crop/background coordinates, and threshold scan grids to match your data. The raw `.tga` frames live in the [upstream repository](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic).

Note that Inputs 28–29 export the training and total HDF5 files; to re-export `atom_tricky_data.h5` from scratch, add an `Export["atom_tricky_data.h5", ...]` call at the end of Input 31.

## Data format
The HDF5 files store `images` (`[N, 7, 7]`) and binary `labels` (`[N]`, values 0/1):
- `atom_train_data.h5`: 13,216 clear patches (used for the 80/20 split with seed 42).
- `atom_tricky_data.h5`: 1,484 ambiguous patches from the overlap region between the two Gaussians.
- `atom_total_data.h5`: all 14,700 patches.

Original notebooks with saved outputs are preserved under `archive/original_notebooks/`.
