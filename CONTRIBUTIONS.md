# Personal contribution — Yu Zhou

My principal contribution is a **Mathematica optical-tweezer array-analysis pipeline**, followed by dataset construction and neural-classifier experiments. This description is based on a cell-level inspection of both Mathematica notebooks, the pre-export version, both classifier notebooks, account-linked commits, and my clarification that I performed most of this project work. No percentage of team authorship is inferred from file sizes or commit counts.

## Mathematica analysis
| Work | Implementation evidence in the full notebook |
|---|---|
| Import and prepare the measurement series | Input 1: `FileNames`, `Import[..., "UnsignedInteger16"]`, `Partition[...,140]`, 300-frame `Table`, `Mean`, and cropped array matrices |
| Estimate and subtract background | Inputs 3 and 6: `bgnoise`, `subtrcroppedavgmatrix`, `subtrcroppedmatrixlist` |
| Develop single-site readout and loading estimates | Inputs 5–8: 7×7 site selection, ROI-sum histogram, template-weighted statistic, thresholded loading fractions |
| Locate the array and construct all site ROIs | Inputs 11–13: `MaxDetect[...,20]`, `Position`, explicit removal of `{15,65}`, radius-3 ROI bounds; saved output shows 49 sites |
| Compensate for site-intensity variation | Inputs 14–16: `lightstrengthlist`, `weightlist=Mean[lightstrengthlist]/lightstrengthlist`, `signaloverroi`, `MapThread` |
| Compare ordinary and spatially weighted readout | Inputs 16–20: `allatomscountlist` and `signaloverroi2`/`allatomscountlist2`; the latter sums elementwise products with the average-image template |
| Fit empty/occupied signal populations | Inputs 21–23: two Gaussian components plus constant baseline, histogram-bin centers, `NonlinearModelFit`, fit/histogram visualizations |
| Select thresholds through a model-error calculation | Inputs 24–26: Gaussian-tail `NIntegrate`, threshold scans, and `bestthreshold1/2`, `bestfidelities1/2` |
| Build supervised and difficult-example datasets | Inputs 27–31: fitted means/absolute widths, `a=μ0+1.5σ0`, `b=μ1−1.5σ1`, ROI patch selection, threshold-derived labels, HDF5 preparation/export |

These input ordinals refer to actual Input-style cells in the current original notebook, including exploratory cells. [MATHEMATICA_PIPELINE.md](docs/MATHEMATICA_PIPELINE.md) gives stable cell UUIDs, source revisions, and interpretation details.

## Progression shown by the files and commits
- **12 October:** uploaded `未命名-1.nb`, containing image import/background subtraction and exploratory single-site signal/loading analysis.
- **14 October:** uploaded `tweezer array project mathmatica.nb`. The version before the later export commit already contains array-center detection, ROI normalization, both readout methods, double-Gaussian fits, and threshold/fidelity calculations. It contains 26 Input-style cells.
- **22 October:** modified that notebook and added HDF5 files plus the ordinary and equivariant classifier notebooks. The final Mathematica file contains 31 Input-style cells. This later export/training step does not describe the full earlier Mathematica contribution.

The full notebook reuses some initial single-site work and extends it to array-wide statistics. In the early file the template expression uses matrix `Dot`; the full-array version uses elementwise multiplication followed by summation. This is another reason to read the code rather than treat the uploads as equivalent.

## PyTorch experiments
I implemented and evaluated the `SimpleAtomCNN` and `C4AtomCNN` experiment notebooks on 7×7 patches. They use split seed 42, an 80/20 patch split, Adam, 15 epochs, and the same learning-rate/weight-decay settings. I compared unrotated and 90°/180°/270°-rotated evaluations and model parameter counts. The ordinary CNN notebook also evaluates 1,484 ambiguous patches; the C4 notebook does not contain that corresponding evaluation.

## Team and dependency boundary
The original `Python/main.py` and `Python/models/imageprocessing.py` explicitly name Sanjay. The expanded `Python/Python1/Python/` entry point credits Nico's analysis, and its loader also identifies Nico's updates. That separate code includes header-aware 16-bit reading, per-frame backgrounds, per-site fits, bootstrap uncertainty, and diagnostics. I do not claim those implementations as mine merely because they are in the same project repository.

The Mathematica fitting/statistics implementation and my CNN/ENN notebooks are distinct from that separate Python analysis. I do not claim to have authored PyTorch or e2cnn, invented Gaussian discrimination or equivariant-network theory, or performed unrecorded experimental data acquisition.

## AI assistance
The Mathematica notebook explicitly notes that some plot-formatting parameters are AI-generated. Its training/total HDF5 export cells carry `ChatGeneratedCell` metadata. These records are retained. Metadata alone does not establish how every line was produced, but the earlier portfolio wording that overlooked these records was incomplete. Portfolio editing also used AI assistance for documentation and small data-path changes. No new experimental results were generated during curation.

## Original commit evidence

| Date (UTC) | Commit | Files / evidence |
|---|---|---|
| 2026-10-22 | [Add files via upload](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/commit/869c65d145af388d592bd697a502bbb8b2388e1b) | `Mathematica/atom_total_data.h5`; `Mathematica/atom_train_data.h5`; `Mathematica/atom_tricky_data.h5`; `Mathematica/tweezer array project mathmatica.nb`; `Mathematica/tweezer_array_ENN.ipynb`; `Mathematica/tweezr_array_CNN.ipynb` |
| 2026-10-22 | [Create dataset](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/commit/81c6e67da1d19bd5520de2b6e886df0ca2b89a0b) | `dataset` |
| 2026-10-14 | [Add files via upload](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/commit/f5ede91152126a47d39ced30ecfd79c33c46fa4f) | `Mathematica/tweezer array project mathmatica.nb` |
| 2026-10-12 | [Add files via upload](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/commit/8feed1b886c8405519170748f2b4202abff9878e) | `Mathematica/未命名-1.nb` |


## Suggested application wording

> Developed a Mathematica analysis pipeline for optical-tweezer fluorescence images, covering background subtraction, array-site localization, ROI intensity normalization, and comparison of integrated-count and template-weighted readout. Fitted two-population Gaussian signal models and optimized classification thresholds using model-based fidelity estimates. Constructed 7×7 image-patch datasets and evaluated ordinary and C4-equivariant CNNs for atom-occupancy classification and rotation robustness.

For numerical claims, use [RESULTS.md](docs/RESULTS.md) and distinguish model-estimated readout fidelity from agreement with threshold-derived labels.
