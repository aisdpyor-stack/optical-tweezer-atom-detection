# Running the original code and data provenance

This portfolio links the existing collaborative materials. It does not redistribute code or datasets in its current file tree. Obtain appropriate permission before copying or using team materials.

## Original source
- [CNN notebook](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/blob/869c65d145af388d592bd697a502bbb8b2388e1b/Mathematica/tweezr_array_CNN.ipynb)
- [C4 notebook](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/blob/869c65d145af388d592bd697a502bbb8b2388e1b/Mathematica/tweezer_array_ENN.ipynb)
- [Mathematica workflow and HDF5 files](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/tree/869c65d145af388d592bd697a502bbb8b2388e1b/Mathematica)

The notebooks expect `atom_train_data.h5` in the working directory. The CNN's second cell also expects `atom_tricky_data.h5`. Run from the original Mathematica directory with the required files available and run cells in order in a fresh kernel.

The code imports PyTorch, h5py, tqdm, and (for the equivariant model) e2cnn. The original project does not provide a complete pinned environment for these classifiers. CPU execution is supported in the code; CUDA is selected when available. Older e2cnn internals may require compatibility work on recent dependencies. Training and package compatibility were not rerun during portfolio preparation.

## Data interpretation
The code expects HDF5 keys `images` ([N, 7, 7]) and `labels` ([N], binary 0/1). Saved outputs report 13,216 ordinary samples and 1,484 ambiguous samples. The split seed 42 controls the 80/20 split, not all training randomness.

My original commit describes ambiguous samples as lying between two Gaussian distributions. Independent label validation and grouping by source measurement are not established in the inspected notebooks. The broader image-processing pipeline and physical measurements are collaborative inputs; this portfolio does not claim them as my sole work.

## Rights
No repository-wide license was found in the team source. Links and contribution evidence do not establish additional reuse rights. Confirm permissions and data-sharing terms with the relevant authors before a separate redistribution.
