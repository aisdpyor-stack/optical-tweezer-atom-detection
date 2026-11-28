# Array readout and classifier results

## Mathematica array readout

The main notebook records 300 frames and 49 selected sites, producing 14,700 7×7 patches. Its clearer training pool has 13,216 patches and the ambiguous interval has 1,484.

| Readout statistic | Best threshold in the recorded scan | Gaussian-model fidelity |
|---|---:|---:|
| Site-normalized integrated ROI counts | 2,680 | 0.9982550819947292 |
| Site-normalized average-template inner product | 235,771 | 0.9882921974641492 |

These are estimates from fitted histogram populations and integrated Gaussian tails. They are not measured ground-truth fidelities and are not CNN accuracies. The template statistic did not outperform ROI integration on this estimate. The scans are limited to the grids described in [MATHEMATICA_PIPELINE.md](MATHEMATICA_PIPELINE.md). Earlier printed loading fractions use different preliminary thresholds.

## Classifier source evidence
Original CNN and ENN notebooks were added in [Yu Zhou's commit](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/commit/869c65d145af388d592bd697a502bbb8b2388e1b). Their saved outputs are viewable in the [original Mathematica directory](https://github.com/sanjayjaja/OpticalTweezers_PythonMathematic/tree/869c65d145af388d592bd697a502bbb8b2388e1b/Mathematica).

| Evaluation | CNN | C4 model |
|---|---:|---:|
| Ordinary split, unrotated | 100.00% | 99.92% |
| Ordinary split, rotated | 100.00% | 99.92% |
| Ambiguous set, unrotated (1,484 images) | 87.94% | Not recorded |
| Ambiguous set, rotated (1,484 images) | 88.12% | Not recorded |
| Trainable parameters | 9,586 | 1,602 |

Rotated accuracy averages predictions over 90°, 180°, and 270° versions, excluding 0°. The parameter reduction is `1 - 1602/9586 ≈ 83.3%`; it does not establish runtime or energy savings.

## Interpretation
Under this dataset and training setup, the C4 model obtains similar recorded ordinary-split accuracy with fewer parameters. It does not outperform the ordinary CNN on accuracy. The ambiguous-set result exposes a more difficult regime that is obscured by the ordinary split's near-ceiling performance.

## Limits
- These are historical saved outputs, not a new reproduction or multi-run estimate.
- Split seed 42 controls the random split; initialization and batch order are not fully seeded.
- The code splits individual patches. Independence across source frames/measurements is not established, so leakage from correlated samples cannot be ruled out.
- Data-selection/label provenance needs confirmation from the experimental workflow. The commit describes selection relative to two Gaussian distributions; no independent ground-truth audit is included.
- Only the ordinary CNN has a saved ambiguous-set evaluation.
- The evaluation split is inspected during training; future model selection should use a validation set.
- There is no evidence here for generalization to new cameras, atom species, experimental sessions, or deployment.

## Connection between the analysis and learning tasks
The Mathematica code supplies more than data export: it creates the readout statistics, fits the populations, chooses thresholds, and constructs labels. The clearer pool is selected with fitted mean/width cuts; ambiguous examples are selected between those cuts. Thus ordinary-split accuracy describes agreement with a threshold-based labeling procedure, not independently verified atom states. Random patch splitting may mix sites and frames from the same experimental series. The code does not establish generalization across new measurement runs.

The saved source lacks the executable ambiguous-dataset Export call, although its filename appears in saved output and the HDF5 artifact is committed. The classifier notebooks can consume the existing file; regeneration from the Mathematica source alone has this documented gap.
