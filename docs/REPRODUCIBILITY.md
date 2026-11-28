# Running the code and data provenance

## Installation and execution
From the repository root:
```bash
python -m venv .venv
# Activate .venv using your operating system's command.
python -m pip install -r requirements.txt
cd notebooks
jupyter lab
```
Run `atom_cnn.ipynb` or `atom_c4_enn.ipynb` in a fresh kernel with working directory `notebooks/`. Paths point to `../data/atom_train_data.h5`; the CNN's second cell additionally evaluates `../data/atom_tricky_data.h5`. The C4 notebook saves a checkpoint under `notebooks/models/`.

The original code imports PyTorch, h5py, tqdm, and e2cnn. The dependency list is an installation starting point, not a tested lockfile. CPU execution is supported in the code; CUDA is selected when available. Older e2cnn internals may require compatibility work with recent packages.

## Mathematica stage
The primary contribution is the [array analysis](MATHEMATICA_PIPELINE.md). Open the [main .nb](../mathematica/tweezer_array_preparation.nb) in Mathematica and adapt its hardcoded S41 path, frame count, image width, crop/background coordinates, manual center exclusion, and threshold grids before running cells in order. Existing HDF5 files do not replace the raw camera frames required by this stage. No Mathematica execution was performed during curation.

Inputs 28–29 contain training/total HDF5 exports. The final ambiguous-sample cell constructs images/labels but lacks an executable Export call despite a saved filename output. The existing committed artifact is usable by the classifier notebooks, but a complete from-raw-data reproduction needs that missing generation step restored and tested. See [source evidence](MATHEMATICA_PIPELINE.md).

## Original materials
The two original classifier notebooks and their historical outputs are retained under `archive/original_notebooks/`. Curated copies have descriptive names, relative data paths, introductory provenance notes, and cleared outputs. The Mathematica preparation file and the three HDF5 files are unchanged Git blobs from the original project.

The full original collaborative project remains at [sanjayjaja/OpticalTweezers_PythonMathematic](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic). Unrelated image-processing files have not been duplicated into the curated file tree.

## Data interpretation
The code expects HDF5 keys `images` ([N, 7, 7]) and `labels` ([N], binary 0/1). Historical outputs report 13,216 ordinary samples and 1,484 ambiguous samples. Split seed 42 controls the 80/20 split, not all training randomness. The total-data file is retained for provenance and is not read by these classifier notebooks.

The original contribution describes ambiguous samples as lying between two Gaussian distributions. Independent label validation and grouping by source measurement are not established in the inspected notebooks.

## Verification status
The curated notebooks were checked for notebook structure and Python syntax. Data and original notebook blob identities were preserved. Training, package compatibility, and historical numerical results were not independently rerun during portfolio preparation.
