# Atom Detection in Optical-Tweezer Images
**Yu Zhou · Collaborative project · October 2026**

A research portfolio documenting my contribution to binary atom-occupancy classification from 7×7 grayscale image patches, comparing ordinary CNN and C4-equivariant models.

This is my research portfolio fork of [the original project repository](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic). It presents my work on data preparation, CNN/C4-equivariant classification, and evaluation, while retaining original authorship and Git history.

## Code and contribution evidence
- [Curated CNN notebook](notebooks/atom_cnn.ipynb) · [Curated C4-equivariant notebook](notebooks/atom_c4_enn.ipynb).
- [HDF5 datasets](data/) · [Mathematica preparation notebook](mathematica/tweezer_array_preparation.nb).
- [Original CNN notebook](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/blob/869c65d145af388d592bd697a502bbb8b2388e1b/Mathematica/tweezr_array_CNN.ipynb).
- [Original C4-equivariant notebook](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/blob/869c65d145af388d592bd697a502bbb8b2388e1b/Mathematica/tweezer_array_ENN.ipynb).
- [Original Mathematica preparation notebook](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/blob/869c65d145af388d592bd697a502bbb8b2388e1b/Mathematica/tweezer%20array%20project%20mathmatica.nb).
- [My contribution and original commit evidence](CONTRIBUTIONS.md).
- [Results and limitations](docs/RESULTS.md) · [Running the code and data provenance](docs/REPRODUCIBILITY.md).

## My contribution
- Added Mathematica notebook work and later extended the workflow to export HDF5 image/label datasets.
- Exported training/total datasets and a separate set of ambiguous samples described in my commit as lying between two Gaussian distributions.
- Implemented and trained ordinary CNN and C4-equivariant classifiers using the same seeded 80/20 split.
- Evaluated unrotated images and 90°, 180°, and 270° rotations; evaluated the ordinary CNN on the additional ambiguous set.

I carried out the data-export and classifier work described above. The broader repository also includes collaborators' work; original source links and commit evidence are retained in [CONTRIBUTIONS.md](CONTRIBUTIONS.md).

## Recorded results
These values are saved outputs in the original notebooks at [source commit 869c65d](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/commit/869c65d145af388d592bd697a502bbb8b2388e1b). They were not independently rerun for this portfolio.

| Model | Parameters | Ordinary test accuracy | Rotated test accuracy |
|---|---:|---:|---:|
| CNN | 9,586 | 100.00% | 100.00% |
| C4-equivariant CNN | 1,602 | 99.92% | 99.92% |

The C4 model uses approximately **83.3% fewer trainable parameters**, but these runs do not establish an accuracy advantage. The ordinary CNN's ambiguous-set accuracies were **87.94%** unrotated and **88.12%** rotated on 1,484 samples. No corresponding ambiguous-set C4 result was found in the saved notebook.

## Experimental setup
13,216 samples from `atom_train_data.h5` are split into 10,572 training and 2,644 evaluation samples with split seed 42. Both models use Adam, 15 epochs, batch size 50, learning rate 1e-4, and weight decay 1e-5. Labels are binary (0/1).

Labels and ambiguous samples are part of the team's existing processing workflow; independent ground-truth validation and frame-level split provenance are not established here. High accuracy on this split should not be interpreted as validated performance on a new physical experiment.

## Run the notebooks
From the repository root:
```bash
python -m pip install -r requirements.txt
cd notebooks
jupyter lab
```
Open either notebook in a fresh kernel and run cells in order. The CNN's second cell evaluates ambiguous samples after training. See [reproducibility notes](docs/REPRODUCIBILITY.md) for environment limitations.

## Repository layout
```text
notebooks/     Curated classifiers with cleared outputs
data/          Existing HDF5 files, unchanged
mathematica/   Preparation notebook from the source project
archive/       Original classifier notebooks with saved outputs
docs/          Results, reproduction notes, and provenance
```

## Attribution and reuse
Publication of these existing project materials in this personal GitHub portfolio was confirmed by Yu Zhou on 28 November 2026. This is not a new repository-wide license over all inherited materials. Original attribution and history remain intact; e2cnn is developed by [QUVA-Lab/e2cnn](https://github.com/QUVA-Lab/e2cnn). See [provenance notes](docs/RIGHTS_AND_PROVENANCE.md).
