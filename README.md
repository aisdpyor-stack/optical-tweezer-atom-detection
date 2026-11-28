# Optical-Tweezer Array Analysis and Atom Detection
**Yu Zhou · Mathematica image analysis and PyTorch experiments · October 2026**

I implemented a Mathematica workflow to analyze fluorescence images of an optical-tweezer array: background correction, site localization, ROI construction, site-intensity normalization, comparison of two readout statistics, and double-Gaussian threshold/fidelity analysis. I then constructed labeled image-patch datasets and compared ordinary and C4-equivariant CNNs.

The Mathematica analysis is a principal part of this project, not merely a file-export step. This portfolio fork retains the [original collaborative source](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic), authorship, and commit history.

## Start with the Mathematica analysis
- [Full array-analysis notebook](mathematica/tweezer_array_preparation.nb) — the primary analysis, despite its earlier “preparation” filename.
- [Detailed pipeline and source-cell evidence](docs/MATHEMATICA_PIPELINE.md).
- [Initial single-site notebook](archive/original_notebooks/initial_single_site_analysis.nb).
- [My contribution and dated commit evidence](CONTRIBUTIONS.md).

## What I implemented
1. **Image preparation:** import 300 camera frames, reconstruct pixel matrices, average/crop the array, and estimate/subtract a background level.
2. **Array analysis:** detect candidate centers with `MaxDetect`, remove one selected candidate, and construct 7×7 ROIs. Saved outputs show 49 selected sites.
3. **Signal extraction:** measure integrated ROI counts and an average-image-template inner product, with site weights to compensate for spatial intensity differences; estimate loading fractions from thresholded signals.
4. **Statistical readout:** fit two Gaussian populations plus a constant baseline using `NonlinearModelFit`, integrate model tails, and scan thresholds to estimate discrimination fidelity for both signal statistics.
5. **Learning datasets:** use fitted means/widths to select clearer examples and an ambiguous interval; assign threshold-derived labels and construct ordinary, total, and ambiguous HDF5 datasets.
6. **Neural comparison:** train CNN and C4-equivariant classifiers, compare parameter counts and robustness to quarter-turn rotations, and evaluate the CNN on the ambiguous set.

See [the pipeline](docs/MATHEMATICA_PIPELINE.md) for the precise functions, cell references, and limits.

## Recorded evidence
These are historical notebook outputs, not newly reproduced measurements.

| Mathematica output | Recorded value |
|---|---:|
| Frames × selected sites | 300 × 49 |
| Total 7×7 patches | 14,700 |
| Clearer training-pool patches | 13,216 |
| Ambiguous patches | 1,484 |
| ROI-sum model fidelity at scanned threshold 2,680 | 99.8255% |
| Template-inner-product model fidelity at scanned threshold 235,771 | 98.8292% |

The last two values are **Gaussian-model estimates**, not independently measured atom-identification accuracies. The template method did not yield a higher estimated fidelity in these saved outputs.

| Neural model | Parameters | Ordinary / rotated test accuracy |
|---|---:|---:|
| CNN | 9,586 | 100.00% / 100.00% |
| C4-equivariant CNN | 1,602 | 99.92% / 99.92% |

The C4 model has approximately 83.3% fewer parameters without an observed accuracy advantage. The CNN records 87.94% / 88.12% on unrotated/rotated ambiguous samples. Labels are derived from the Mathematica thresholding workflow, so these accuracies measure agreement with those labels. See [results and limitations](docs/RESULTS.md).

## Code and running instructions
- [CNN notebook](notebooks/atom_cnn.ipynb) · [C4 notebook](notebooks/atom_c4_enn.ipynb) · [existing HDF5 files](data/).
- [Mathematica setup and notebook caveats](mathematica/README.md).
- [Python execution and reproducibility](docs/REPRODUCIBILITY.md).

```text
mathematica/   Main array-analysis notebook and setup notes
notebooks/     Curated PyTorch classifiers
data/          Existing HDF5 files
archive/       Original classifier outputs and initial single-site analysis
docs/          Pipeline, results, provenance, and documentation audit
```

## Attribution
The original repository also contains Python work credited in its source to Sanjay and Nico. That separate implementation, including its bootstrap/fit-check extensions, is not presented as my contribution. The e2cnn dependency is developed by [QUVA-Lab/e2cnn](https://github.com/QUVA-Lab/e2cnn). My contribution is documented through the Mathematica and classifier files in [CONTRIBUTIONS.md](CONTRIBUTIONS.md).

Publication of the existing project materials in this personal GitHub portfolio was confirmed by Yu Zhou on 28 November 2026. No new repository-wide license was added. See [provenance notes](docs/RIGHTS_AND_PROVENANCE.md).
