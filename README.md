# Atom Detection in Optical-Tweezer Images
**Yu Zhou · Collaborative project · October 2026**

A research portfolio documenting my contribution to binary atom-occupancy classification from 7×7 grayscale image patches, comparing ordinary CNN and C4-equivariant models.

This is a documentation-focused personal fork of [the collaborative source repository](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic). The original authorship and Git history are retained. Code and data are linked to the original project rather than repackaged in this portfolio's current file tree.

## Code and contribution evidence
- [Original CNN notebook](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/blob/869c65d145af388d592bd697a502bbb8b2388e1b/Mathematica/tweezr_array_CNN.ipynb).
- [Original C4-equivariant notebook](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/blob/869c65d145af388d592bd697a502bbb8b2388e1b/Mathematica/tweezer_array_ENN.ipynb).
- [Original Mathematica preparation notebook](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/blob/869c65d145af388d592bd697a502bbb8b2388e1b/Mathematica/tweezer%20array%20project%20mathmatica.nb).
- [My contribution and original commit evidence](CONTRIBUTIONS.md).
- [Results and limitations](docs/RESULTS.md) · [Running the original code and data provenance](docs/REPRODUCIBILITY.md).

## My contribution
- Added Mathematica notebook work and later extended the workflow to export HDF5 image/label datasets.
- Exported training/total datasets and a separate set of ambiguous samples described in my commit as lying between two Gaussian distributions.
- Implemented and trained ordinary CNN and C4-equivariant classifiers using the same seeded 80/20 split.
- Evaluated unrotated images and 90°, 180°, and 270° rotations; evaluated the ordinary CNN on the additional ambiguous set.

The complete Python image-processing workflow and experimental data are collaborative inputs. Uploading a file is evidence of contribution, not proof of sole authorship of every component. See [CONTRIBUTIONS.md](CONTRIBUTIONS.md).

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

## Attribution and reuse
See the [rights and provenance review](docs/RIGHTS_AND_PROVENANCE.md) for the checks performed and a draft permission request. GitHub explicitly permits viewing and forking public repositories within its service; absence of an open-source license still leaves broader redistribution and relicensing unconfirmed.

The source repository has no explicit repository-wide license at the time of preparation. This portfolio adds documentation and links; it does not add a license or grant rights over team code/data. The current file tree intentionally contains no repackaged team code or datasets. Original fork history remains available for provenance. Confirm rights with the relevant authors before a separate code/data redistribution. e2cnn is a separate dependency developed by [QUVA-Lab/e2cnn](https://github.com/QUVA-Lab/e2cnn).
