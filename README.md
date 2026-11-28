# Optical-Tweezer Array Analysis and Atom Detection
**Yu Zhou · Mathematica image analysis and PyTorch experiments · October 2026**

I built a Mathematica pipeline to analyze fluorescence images of an optical-tweezer array—covering background subtraction, site localization, ROI construction, site-intensity normalization, readout comparisons, and double-Gaussian threshold/fidelity estimation—and then generated labeled image-patch datasets to compare ordinary and C4-equivariant CNNs.

This repository is a personal fork of [sanjayjaja/OpticalTweezers_PythonMathematic](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic).

## Start here
- [Main Mathematica array-analysis notebook](mathematica/tweezer_array_preparation.nb)
- [Detailed Mathematica pipeline](docs/MATHEMATICA_PIPELINE.md)
- [Initial single-site notebook](archive/original_notebooks/initial_single_site_analysis.nb)
- [Personal contributions and commit history](CONTRIBUTIONS.md)

## Overview of the workflow
1. **Image preparation:** import 300 camera frames, reconstruct pixel matrices, average and crop the array region, and subtract background noise.
2. **Array localization:** detect candidate site centers with `MaxDetect`, remove one outlier peak, and construct 7×7 ROIs across 49 array sites.
3. **Signal extraction:** compute both integrated ROI counts and an average-image-template inner product, weighted per site to compensate for spatial intensity variation, and estimate loading fractions.
4. **Statistical readout:** fit two Gaussian populations plus a constant baseline via `NonlinearModelFit`, integrate the overlap tails, and scan thresholds to estimate readout fidelity for both statistics.
5. **Dataset creation:** use the fitted means and widths to separate clear examples from an ambiguous middle band, assign threshold-based labels, and build ordinary, total, and ambiguous HDF5 datasets.
6. **Neural comparison:** train ordinary and C4-equivariant CNNs on 7×7 patches, compare parameter counts and 90°/180°/270° rotation robustness, and evaluate the CNN on the ambiguous set.

See [MATHEMATICA_PIPELINE.md](docs/MATHEMATICA_PIPELINE.md) for the exact functions and cell references.

## Results
Values below come from the saved notebook outputs.

| Mathematica output | Value |
|---|---:|
| Frames × selected sites | 300 × 49 |
| Total 7×7 patches | 14,700 |
| Clear training-pool patches | 13,216 |
| Ambiguous patches | 1,484 |
| ROI-sum model fidelity (threshold 2,680) | 99.83% (99.8255%) |
| Template inner-product model fidelity (threshold 235,771) | 98.83% (98.8292%) |

The last two numbers are Gaussian-model fidelity estimates from the fitted distributions; in this dataset, simple integrated ROI counts gave a higher estimated fidelity than the template inner product.

| Neural model | Parameters | Ordinary / rotated test accuracy |
|---|---:|---:|
| CNN | 9,586 | 100.00% / 100.00% |
| C4-equivariant CNN | 1,602 | 99.92% / 99.92% |

Both networks match the same `16 → 32 → 16` scalar channel widths (`4/8/4` regular C4 fields), so the ~83.3% parameter reduction comes from C4 weight sharing and `GroupPooling` under matched channel counts rather than a smaller channel budget. Under the shared 15-epoch, `lr = 1e-4` setup, the C4 model converges more slowly early on (Epoch 1: `52.42%` vs. `99.81%`) while maintaining identical unrotated and rotated test accuracy across every epoch. On the 1,484 ambiguous patches, the CNN reaches **87.94%** (unrotated) and **88.12%** (rotated). Since patch labels come from the Mathematica thresholding pipeline, these accuracies measure agreement with those labels; see [RESULTS.md](docs/RESULTS.md) for details.

## Code and running instructions
- [CNN notebook](notebooks/atom_cnn.ipynb) · [C4 notebook](notebooks/atom_c4_enn.ipynb) · [HDF5 datasets](data/)
- [Mathematica setup notes](mathematica/README.md)
- [Python execution and notes](docs/REPRODUCIBILITY.md)

```text
mathematica/   Main array-analysis notebook and setup notes
notebooks/     Curated PyTorch classifiers
data/          HDF5 patch datasets
archive/       Original classifier notebooks (with saved outputs) and initial single-site notebook
docs/          Pipeline guide, results, and setup notes
```

## Attribution
The original collaborative repository also includes separate Python image-processing work by Sanjay and Nico (kept at the upstream source). The equivariant classifier uses [QUVA-Lab/e2cnn](https://github.com/QUVA-Lab/e2cnn). See [CONTRIBUTIONS.md](CONTRIBUTIONS.md) for details.
