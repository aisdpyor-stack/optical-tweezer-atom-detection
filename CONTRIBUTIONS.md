# Personal contribution — Yu Zhou

My main contribution is the **Mathematica optical-tweezer array-analysis pipeline**, followed by HDF5 dataset construction and PyTorch classifier experiments.

## Mathematica analysis
| Stage | Implementation in the main notebook |
|---|---|
| Import and frame preparation | Input 1: `FileNames`, `Import[..., "UnsignedInteger16"]`, `Partition[...,140]`, 300-frame `Table`, `Mean`, and cropped array matrices |
| Background subtraction | Inputs 3 & 6: `bgnoise`, `subtrcroppedavgmatrix`, `subtrcroppedmatrixlist` |
| Single-site exploration | Inputs 5–8: 7×7 site selection, ROI-sum histogram, template-weighted statistic, thresholded loading fractions |
| Array localization and ROIs | Inputs 11–13: `MaxDetect[...,20]`, `Position`, removal of `{15,65}`, radius-3 ROI bounds across 49 sites |
| Site-intensity normalization | Inputs 14–16: `lightstrengthlist`, `weightlist = Mean[lightstrengthlist]/lightstrengthlist`, `signaloverroi`, `MapThread` |
| Readout comparison | Inputs 16–20: `allatomscountlist` vs. `signaloverroi2`/`allatomscountlist2` (elementwise product with the average-image template) |
| Double-Gaussian fitting | Inputs 21–23: two Gaussian components plus a constant baseline, histogram-bin centers, `NonlinearModelFit`, overlay plots |
| Threshold & fidelity scan | Inputs 24–26: Gaussian-tail `NIntegrate`, threshold scans, `bestthreshold1/2`, `bestfidelities1/2` |
| Dataset construction | Inputs 27–31: fitted means/widths, `a = μ0 + 1.5σ0`, `b = μ1 − 1.5σ1`, patch selection, threshold-derived labels, HDF5 export |

See [MATHEMATICA_PIPELINE.md](docs/MATHEMATICA_PIPELINE.md) for cell UUIDs and implementation details.

## Development timeline
- **12 October:** `未命名-1.nb` — initial frame import, background subtraction, and single-site readout/loading exploration.
- **14 October:** `tweezer array project mathmatica.nb` — expanded to the full 49-site array with center detection, ROI normalization, both readout methods, double-Gaussian fits, and threshold/fidelity scans (26 Input cells). Note that the full-array notebook switches from matrix `Dot` to elementwise multiplication followed by summation for the template statistic.
- **22 October:** updated the Mathematica notebook with dataset selection and HDF5 export (31 Input cells), and added the HDF5 datasets plus the ordinary CNN and C4-equivariant CNN notebooks.

## PyTorch experiments
I implemented and evaluated `SimpleAtomCNN` and `C4AtomCNN` on 7×7 patches using an 80/20 split (seed 42), Adam, and 15 epochs with matching learning-rate and weight-decay settings. I compared parameter counts and unrotated vs. 90°/180°/270°-rotated accuracy, and evaluated the ordinary CNN on the 1,484 ambiguous patches.

## Collaborator work
In the upstream repository, `Python/main.py` and `Python/models/imageprocessing.py` are Sanjay's work, and `Python/Python1/Python/` contains Nico's separate Python analysis (header-aware 16-bit loading, per-frame backgrounds, per-site fits, and bootstrap diagnostics). Those scripts are kept in the upstream repo rather than duplicated here.

## AI assistance
Some plot-formatting parameters and HDF5 export cells in the Mathematica notebook were generated with AI assistance (noted in the notebook comments and `ChatGeneratedCell` metadata).

## Original commit history

| Date (UTC) | Commit | Files |
|---|---|---|
| 2026-10-22 | [Add files via upload](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/commit/869c65d145af388d592bd697a502bbb8b2388e1b) | `Mathematica/atom_total_data.h5`; `Mathematica/atom_train_data.h5`; `Mathematica/atom_tricky_data.h5`; `Mathematica/tweezer array project mathmatica.nb`; `Mathematica/tweezer_array_ENN.ipynb`; `Mathematica/tweezr_array_CNN.ipynb` |
| 2026-10-22 | [Create dataset](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/commit/81c6e67da1d19bd5520de2b6e886df0ca2b89a0b) | `dataset` |
| 2026-10-14 | [Add files via upload](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/commit/f5ede91152126a47d39ced30ecfd79c33c46fa4f) | `Mathematica/tweezer array project mathmatica.nb` |
| 2026-10-12 | [Add files via upload](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/commit/8feed1b886c8405519170748f2b4202abff9878e) | `Mathematica/未命名-1.nb` |

See [RESULTS.md](docs/RESULTS.md) for the recorded experimental numbers.
