# Mathematica pipeline guide

## Source notebooks
- **Main array notebook:** [tweezer_array_preparation.nb](../mathematica/tweezer_array_preparation.nb) (from [tweezer array project mathmatica.nb](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/blob/309df3e4993f0edd0999cbee3a8caa91cb2ac175/Mathematica/tweezer%20array%20project%20mathmatica.nb)).
- **Initial single-site notebook:** [initial_single_site_analysis.nb](../archive/original_notebooks/initial_single_site_analysis.nb) (originally `未命名-1.nb`).

## 1. Camera frames, average image, and background
- **Input 1:** loads 300 `*.tga` frames as unsigned 16-bit integers, skips the 9-value header (`[[10;;]]`), reshapes rows to width 140, averages the stack, and crops a 72×74 array region.
- **Inputs 3 & 6:** estimates a scalar background level (`bgnoise`) from a background patch of the average image and subtracts it from all cropped frames.

## 2. Single-site exploration and full-array ROIs
- **Inputs 5–8:** explores a single 7×7 site with integrated counts, a template-weighted statistic, and preliminary loading fractions.
- **Inputs 11–13:** runs `MaxDetect[subtrcroppedavgmatrix, 20]` to find candidate peaks, manually excludes one outlier at `{15, 65}`, and builds ±3-pixel (7×7) ROI bounds around the remaining **49 sites**.

## 3. Site normalization and readout statistics
- **Inputs 14–16:** sums each site's signal across all 300 frames and computes per-site weights `Mean[lightstrengthlist] / lightstrengthlist[[site]]` to compensate for spatial brightness variation. `signaloverroi` yields weighted ROI sums for all `49 × 300 = 14,700` patches.
- **Input 19 (`signaloverroi2`):** multiplies each frame's ROI elementwise by the corresponding background-subtracted average-image ROI, sums the pixels, and applies the site weight (an average-template inner-product readout).

## 4. Double-Gaussian fits
- **Inputs 21–23:** computes histogram bin centers with `MovingAverage[edges, 2]` and fits a two-Gaussian-plus-constant-baseline model to each readout statistic using `NonlinearModelFit`, then overlays the fits on the histograms.

## 5. Threshold and fidelity scans
- **Inputs 24–26:** integrates the misclassified tails of the two fitted Gaussians on either side of a candidate threshold, normalizes by the total fitted Gaussian area (excluding the baseline), and subtracts from 1.
- Scans `Range[1700, 5000]` for ROI sums and `Range[235700, 236000]` for the template inner product:
  - `bestthreshold1 = 2680`, `bestfidelities1 = 0.998255`
  - `bestthreshold2 = 235771`, `bestfidelities2 = 0.988292`
- Note: earlier exploratory loading-fraction cells use preliminary thresholds (`3611` and `720000`) rather than these optimized values.

## 6. Dataset construction
- **Input 27:** uses the ROI-sum fitted means and widths to define `a = μ0 + 1.5σ0` and `b = μ1 − 1.5σ1`:
  - Clear examples: weighted ROI sum `< a` (0) or `> b` (1) → `{13216, 7, 7}`.
  - Total set: all patches labeled against `bestthreshold1` → `{14700, 7, 7}`.
  - Ambiguous examples (**Input 31**): patches inside `[a, b]`, labeled against `bestthreshold1` → `{1484, 7, 7}`.
- **Inputs 28–29:** export the training and total HDF5 files. Note that Input 31 constructs the ambiguous set and has a saved output filename (`atom_tricky_data.h5`), but the `Export[...]` call itself was omitted from the saved cell; the exported file is included in `data/`.

## Cell UUID reference
| Section | Input cell UUID |
|---|---|
| Import / crop | `a4f5eb5d-2c2d-2445-bc38-f8ffeb80d700` |
| Background | `917fe748-a922-8a45-98ea-1dcf21187def` |
| Peak detection | `2a8d7a32-8545-e942-8e57-8359659c70fb` |
| Center selection | `0938e690-6386-3644-8c19-637454abcecd` |
| ROIs | `7d5ed31b-d052-de41-a25e-aed93394ed67` |
| Site normalization / ROI sums | `70db325a-650c-1741-8293-70329f79f7d7` |
| Template statistic | `79ad3e50-906c-944c-a42d-4989e301d183` |
| ROI Gaussian fit | `5fe0dec9-cd7c-b14a-8d4a-c8d64bfd523f` |
| Template Gaussian fit | `d71d71a0-b847-8c41-9693-2ecff0e5171a` |
| ROI fidelity scan | `79f266a1-0641-6d42-8f4b-23c137029274` |
| Template fidelity scan | `151af987-4c90-d545-b6e2-e4eb545706ef` |
| Dataset selection | `aa62f984-3a93-6449-a439-e511a7604bae` |
| Ambiguous examples | `b9845138-1ff7-1e49-8903-268736c02b72` |
