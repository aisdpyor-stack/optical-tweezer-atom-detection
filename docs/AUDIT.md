# Documentation and source audit — 28 November 2026

## Scope actually inspected
- Both Mathematica notebooks, all actual Input cells, and saved scalar/dimension outputs; the full notebook's pre-export version was compared with the current version.
- Both optical classifier notebooks, including saved outputs and dataset selection/rotation evaluation code.
- All seven nonempty .py files exposed in the original repository tree, including the expanded Python1 implementation and tests; empty package initializers were inventoried.
- All three Yu Zhou MNIST experiment notebooks and their code/output differences.
- The published project READMEs, contribution summaries, results/run notes, and profile README.

The 7 Python files and 23 code cells across 5 original .ipynb notebooks passed Python AST parsing. This is a syntax/source review, not training, a Mathematica evaluation, a binary-archive audit, a measurement-ground-truth check, or a comprehensive execution test of dependencies. PDFs/slides are linked deliverables; their scanned pages are not treated as code evidence.

## Corrections made
| Earlier presentation | Correction |
|---|---|
| Optical contribution reduced to Mathematica additions/HDF5 export | Documented image/background processing, array-site localization, ROIs, site normalization, two readout statistics, Gaussian fits, threshold scans, loading/model-fidelity estimates, then dataset/classifier work |
| Mathematica linked as a preparation notebook after classifier links | Made the main analysis the first entry point, with a detailed cell/UUID guide |
| Only neural accuracies highlighted | Added historical Gaussian-model estimates, clearly separated from classifier accuracy and true atom-state validation |
| Early summary relied on the 22 October upload description | Added 12/14/22 October progression; full array/statistics work already exists before export |
| Optical AI-use statement missed Mathematica evidence | Added explicit plot-formatting disclosure and ChatGeneratedCell export metadata |
| From-source export appeared complete | Documented missing executable ambiguous-data Export call versus saved filename output |
| Broad Python work could be confused with Yu Zhou's Mathematica implementation | Identified Sanjay/Nico source credits; bootstrap/fit-check/header-reader implementation is not attributed to Yu Zhou |
| MNIST result summary omitted one of four settings and training-curve work | Expanded the other project's summary to the full 2×2 comparison and per-epoch histories; kept the later 6/9 reruns distinct |

## Preserved boundaries
Original code/outputs were not silently rewritten to fit the summary. No new result, authorship percentage, new measurement claim, or unrecorded C8/C12/C16 sweep is asserted. Code ownership and inherited library authorship remain distinguishable.
