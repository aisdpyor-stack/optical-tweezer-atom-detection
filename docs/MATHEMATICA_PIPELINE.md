# Mathematica pipeline: source-level evidence

## Source and reading method
The primary source is [tweezer array project mathmatica.nb](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/blob/309df3e4993f0edd0999cbee3a8caa91cb2ac175/Mathematica/tweezer%20array%20project%20mathmatica.nb), also retained [in this portfolio](../mathematica/tweezer_array_preparation.nb).
The initial notebook is [未命名-1.nb](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/blob/309df3e4993f0edd0999cbee3a8caa91cb2ac175/Mathematica/%E6%9C%AA%E5%91%BD%E5%90%8D-1.nb).
The pre-export full notebook was checked at parent commit `81c6e67da1d19bd5520de2b6e886df0ca2b89a0b`.

The .nb files were read as notebook expressions. Actual Input-style BoxData cells were separated from cached output graphics and internal outline entries. Both versions and the initial notebook were inspected. This is source/output inspection, not a Mathematica kernel rerun.

## 1. Camera frames, average image, and background
Input 1 selects `*.tga`, imports unsigned 16-bit values, skips the initial nine values with `[[10;;]]`, partitions into rows of width 140, and loops over 300 frames. It computes an average and crops a 72×74 array region. This is a dataset-specific reader rather than a general header-validated TGA implementation.

Input 3 estimates a scalar background from a selected region of the average image. Input 6 subtracts that value from all cropped frames. This is not the separate Python implementation's per-frame background correction.

## 2. Single site to full array
Inputs 5–8 first explore a selected 7×7 site, its integrated counts, a template-weighted signal, and thresholded loading fractions.

Inputs 11–13 use `MaxDetect[subtrcroppedavgmatrix,20]`, extract peak positions, explicitly exclude candidate `{15,65}`, and construct row/column bounds ±3 around each retained center. The recorded `Dimensions[centerlist]` is `{49,2}`. Thus the notebook combines automatic candidate finding with an explicit manual exclusion; it should not be described as a completely unsupervised site-selection system.

## 3. Site normalization and two readout statistics
Inputs 14–16 sum each site's signal over the 300 frames. Each site receives weight
`Mean[lightstrengthlist]/lightstrengthlist[[site]]`.
`signaloverroi` then returns a weighted ROI sum per frame. Flattening across sites gives 49×300 = 14,700 measurements.

Input 19 defines `signaloverroi2`: multiply each frame's ROI elementwise by the corresponding background-subtracted average-image ROI, sum its pixels, then apply the site weight. This implements a spatial-template inner-product statistic. It is not a 2D Gaussian spot fit.

The normalization uses average brightness over the observed series; the code does not establish that brightness differences are exclusively optical rather than partly occupancy-related.

## 4. Double-Gaussian fits
Inputs 21–22 form histogram-bin centers using `MovingAverage[edges,2]` and fit histogram counts with `NonlinearModelFit`. Each model has two Gaussian components and a constant baseline. The two signal statistics have separate fitted parameter sets. Input 23 overlays histograms and fits.

The Gaussian components describe empty/occupied signal populations; they are not an independent measurement of the true atom state of each image.

## 5. Threshold/fidelity scans
Inputs 24–26 integrate the two fitted Gaussian tails on the wrong sides of a candidate threshold, divide their sum by the total fitted Gaussian area excluding the baseline, and subtract from one.

The ROI-sum scan uses `Range[1700,5000]`. The inner-product scan uses `Range[235700,236000]`. These are finite user-chosen grids, not a proof of a global optimum over all real thresholds.

Recorded outputs:
- `bestthreshold1 = 2680`; `bestfidelities1 = 0.9982550819947292`.
- `bestthreshold2 = 235771`; `bestfidelities2 = 0.9882921974641492`.

The earlier loading-fraction cells use other explicit thresholds (3611 and 720000 for the pooled statistics). Their recorded fractions must not be relabeled as loading rates at the optimized thresholds.

## 6. Dataset construction
Input 27 takes the fitted lower/upper means and absolute widths from the ROI-sum fit and defines `a=μ0+1.5σ0`, `b=μ1−1.5σ1`.
- Clearer lower/upper examples: weighted ROI sum below a / above b.
- Total-set labels: weighted ROI sum at or below `bestthreshold1` / above it.
- Input 31 constructs ambiguous examples within the inclusive interval [a,b], with labels also assigned using `bestthreshold1`.

Inputs 28–29 contain HDF5 exports for training and total images/labels. Recorded shapes are `{13216,7,7}`, `{14700,7,7}`, and `{1484,7,7}` for training-pool, total, and ambiguous images.

**Source/output inconsistency:** Input 31 ends with a comment about exporting ambiguous samples, but the saved source does not contain the corresponding executable `Export["atom_tricky_data.h5",...]` call. A saved output contains that filename and the .h5 file exists in the original commit. This documents a historical artifact, not a completely reproducible generation step from the saved source alone. The original file has not been silently repaired.

## Cell identifiers
Input order is used above for readability; these UUIDs identify substantive sections even if a notebook is later rearranged.

| Section | Input cell UUID |
|---|---|
| Import/crop | a4f5eb5d-2c2d-2445-bc38-f8ffeb80d700 |
| Background | 917fe748-a922-8a45-98ea-1dcf21187def |
| Peak detection | 2a8d7a32-8545-e942-8e57-8359659c70fb |
| Center selection | 0938e690-6386-3644-8c19-637454abcecd |
| ROIs | 7d5ed31b-d052-de41-a25e-aed93394ed67 |
| Site normalization/ROI sums | 70db325a-650c-1741-8293-70329f79f7d7 |
| Template statistic | 79ad3e50-906c-944c-a42d-4989e301d183 |
| ROI Gaussian fit | 5fe0dec9-cd7c-b14a-8d4a-c8d64bfd523f |
| Template Gaussian fit | d71d71a0-b847-8c41-9693-2ecff0e5171a |
| ROI fidelity scan | 79f266a1-0641-6d42-8f4b-23c137029274 |
| Template fidelity scan | 151af987-4c90-d545-b6e2-e4eb545706ef |
| Dataset selection | aa62f984-3a93-6449-a439-e511a7604bae |
| Ambiguous examples | b9845138-1ff7-1e49-8903-268736c02b72 |

## Authorship and assistance
The initial notebook and full-array notebook were added through Yu Zhou's account-linked commits on 12 and 14 October, respectively; the later export/classifier additions were committed on 22 October. This supports the specific contribution history alongside his authorship clarification. Plot-formatting AI assistance is explicitly noted, and training/total export cells have ChatGeneratedCell tags. Original metadata and files are retained.
