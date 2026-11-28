# Recorded results and limits

## Source evidence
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
